<script setup lang="ts">
import BaseLayout from '@/app/layouts/BaseLayout.vue';
import AppBanners from '@/app/components/app/AppBanners.vue';
import AppModals from '@/app/components/app/AppModals.vue';
import AppCommandBar from '@/app/components/app/AppCommandBar.vue';
import AppLayout from '@/app/components/app/AppLayout.vue';
import AppChatPanel from '@/app/components/app/AppChatPanel.vue';

import { useHistoryHelper } from '@/app/composables/useHistoryHelper';
import { useBackendStatus } from '@/app/composables/useBackendStatus';
import { useTelemetryContext } from '@/app/composables/useTelemetryContext';
import { useTelemetryInitializer } from '@/app/composables/useTelemetryInitializer';
import { useWorkflowDiffRouting } from '@/app/composables/useWorkflowDiffRouting';
import { CODEMIRROR_TOOLTIP_CONTAINER_ELEMENT_ID, HIRING_BANNER, VIEWS } from '@/app/constants';
import { useNDVStore } from '@/features/ndv/shared/ndv.store';
import { useSettingsStore } from '@/app/stores/settings.store';
import LoadingView from '@/app/views/LoadingView.vue';
import { locale } from '@n8n/design-system';
import { setLanguage } from '@n8n/i18n';
// Note: no need to import en.json here; default 'en' is handled via setLanguage
import { useRootStore } from '@n8n/stores/useRootStore';
import axios from 'axios';
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import { useRoute } from 'vue-router';
import { useStyles } from '@/app/composables/useStyles';
import { useExposeCssVar } from '@/app/composables/useExposeCssVar';
import { useFloatingUiOffsets } from '@/app/composables/useFloatingUiOffsets';
import { useWorkflowSync } from '@/app/composables/useWorkflowSync';
import { useToast } from '@/app/composables/useToast';
import { useCanvasOperations } from '@/app/composables/useCanvasOperations';
import { useWorkflowsStore } from '@/app/stores/workflows.store';
import { useExecutionDebugging } from '@/features/execution/executions/composables/useExecutionDebugging';

const route = useRoute();
const rootStore = useRootStore();
const settingsStore = useSettingsStore();
const ndvStore = useNDVStore();
const { setAppZIndexes } = useStyles();
const { toastBottomOffset, askAiFloatingButtonBottomOffset } = useFloatingUiOffsets();

// Initialize undo/redo
useHistoryHelper(route);

// Initialize workflow diff routing management
useWorkflowDiffRouting();

useTelemetryInitializer();

// Initialize global backend status tracking
useBackendStatus();

const loading = ref(true);
const defaultLocale = computed(() => rootStore.defaultLocale);
const isDemoMode = computed(() => route.name === VIEWS.DEMO);
const hasContentFooter = ref(false);

useTelemetryContext({ ndv_source: computed(() => ndvStore.lastSetActiveNodeSource) });

// Global message handler for VS Code workflowSync messages
const toast = useToast();
const { applyRunDataFromFile } = useExecutionDebugging();

async function handleVSCodeWorkflowSync(messageEvent: MessageEvent) {
	// Handle object-based messages from VS Code webview
	if (typeof messageEvent.data === 'object' && messageEvent.data !== null) {
		if (messageEvent.data.type === 'workflowSync') {
			console.log('[App.vue] Received workflowSync message');
			try {
				const { syncWorkflow, navigateToWorkflow } = useWorkflowSync();
				const { initializeWorkspace } = useCanvasOperations();
				const workflowsStore = useWorkflowsStore();
				const workflowData = messageEvent.data.workflow;

				if (!workflowData || !workflowData.name) {
					throw new Error('Invalid workflow data: missing name');
				}

				console.log('[App.vue] Syncing workflow:', workflowData.name);
				const result = await syncWorkflow(workflowData);

				// Navigate to the workflow only if we're not already on it or if it's a new workflow
				// This prevents closing the NDV when syncing after node execution
				if (result.action === 'created' || workflowsStore.workflowId !== result.workflow.id) {
					await navigateToWorkflow(result.workflow.id);
				}

				// Refresh the workflow data in the UI by fetching and initializing workspace
				try {
					const updatedWorkflow = await workflowsStore.fetchWorkflow(result.workflow.id);
					if (updatedWorkflow.checksum) {
						// Check if we're currently viewing this workflow
						if (workflowsStore.workflowId === result.workflow.id) {
							await initializeWorkspace(updatedWorkflow);
							console.log('[App.vue] Workflow UI refreshed');
						}
					}
				} catch (refreshError) {
					console.warn('[App.vue] Failed to refresh workflow UI:', refreshError);
					// Don't throw - sync was successful, refresh is just a nice-to-have
				}

				// Notify VS Code that sync completed
				if (window.parent) {
					window.parent.postMessage(
						JSON.stringify({
							command: 'workflowSyncComplete',
							workflowId: result.workflow.id,
							workflowName: result.workflow.name,
							action: result.action,
						}),
						'*',
					);
				}

				// Show toast message only for new workflow creation
				if (result.action === 'created') {
					toast.showMessage({
						title: 'Workflow Created',
						message: `Created new workflow: ${result.workflow.name}`,
						type: 'success',
					});
				}
			} catch (e) {
				console.error('[App.vue] Workflow sync error:', e);
				if (window.top) {
					window.top.postMessage(
						JSON.stringify({
							command: 'error',
							message: 'Failed to sync workflow',
							error: (e as Error).message,
						}),
						'*',
					);
				}
				toast.showError(e, 'Workflow Sync Error');
			}
		} else if (messageEvent.data.type === 'dataFileLoaded') {
			console.log('[App.vue] Received dataFileLoaded message');
			try {
				const runData = messageEvent.data.runData;

				if (!runData) {
					throw new Error('No runData provided in dataFileLoaded message');
				}

				await applyRunDataFromFile(runData);
				console.log('[App.vue] Applied runData from file');
			} catch (e) {
				console.error('[App.vue] Failed to apply data from file:', e);
				toast.showError(e, 'Failed to load data from file');
			}
		} else if (messageEvent.data.type === 'dataFileError') {
			console.error('[App.vue] Data file error:', messageEvent.data.error);
			toast.showError(
				new Error(messageEvent.data.error || 'Failed to load data file'),
				'Data file error',
			);
		}
	}
}

onMounted(async () => {
	setAppZIndexes();
	logHiringBanner();
	loading.value = false;
	window.addEventListener('message', handleVSCodeWorkflowSync);
});

onBeforeUnmount(() => {
	window.removeEventListener('message', handleVSCodeWorkflowSync);
});

const logHiringBanner = () => {
	if (settingsStore.isHiringBannerEnabled && !isDemoMode.value) {
		console.log(HIRING_BANNER);
	}
};

watch(route, (r) => {
	hasContentFooter.value = r.matched.some(
		(matchedRoute) => matchedRoute.components?.footer !== undefined,
	);
});

watch(
	defaultLocale,
	async (newLocale) => {
		setLanguage(newLocale);

		axios.defaults.headers.common['Accept-Language'] = newLocale;

		void locale.use(newLocale);
	},
	{ immediate: true },
);

const layoutRef = ref<Element | null>(null);

const setLayoutRef = (el: Element) => {
	layoutRef.value = el;
};

useExposeCssVar('--toast--offset', toastBottomOffset);
useExposeCssVar('--ask-assistant--floating-button--margin-bottom', askAiFloatingButtonBottomOffset);
</script>

<template>
	<LoadingView v-if="loading" />
	<BaseLayout v-else id="n8n-app" :class="$style.app">
		<template #banners>
			<AppBanners />
		</template>
		<AppLayout @mounted="setLayoutRef">
			<RouterView />
		</AppLayout>
		<AppModals />
		<AppCommandBar />
		<div :id="CODEMIRROR_TOOLTIP_CONTAINER_ELEMENT_ID" />
		<template #aside>
			<AppChatPanel v-if="layoutRef" :layout-ref="layoutRef" />
		</template>
	</BaseLayout>
</template>

<style lang="scss" module>
// On the root level, whole app is a flex container
// with app grid and assistant sidebar as children
.app {
	height: 100vh;
	overflow: hidden;
}
</style>
