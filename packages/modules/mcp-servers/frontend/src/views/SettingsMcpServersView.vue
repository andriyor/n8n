<script setup lang="ts">
import type { McpServersSettingsDto } from '@n8n/api-types';
import { useDocumentTitle } from '@n8n/composables/useDocumentTitle';
import { useTelemetry } from '@n8n/composables/useTelemetry';
import { useToast } from '@n8n/composables/useToast';
import N8nButton from '@n8n/design-system/components/N8nButton';
import N8nEnterpriseReadinessBadge from '@n8n/design-system/components/EnterpriseReadinessBadge/EnterpriseReadinessBadge.vue';
import N8nLoading2 from '@n8n/design-system/v2/components/Loading/Loading.vue';
import N8nPreviewBadge from '@n8n/design-system/components/PreviewBadge/PreviewBadge.vue';
import N8nSettingsEnableRow from '@n8n/design-system/components/N8nSettingsEnableRow/SettingsEnableRow.vue';
import N8nSettingsLayout from '@n8n/design-system/components/N8nSettingsLayout/SettingsLayout.vue';
import N8nSettingsPageHeader from '@n8n/design-system/components/N8nSettingsPageHeader/SettingsPageHeader.vue';
import N8nSettingsRowGroup from '@n8n/design-system/components/N8nSettingsRowGroup/SettingsRowGroup.vue';
import N8nSettingsSection from '@n8n/design-system/components/N8nSettingsSection/SettingsSection.vue';
import { useI18n } from '@n8n/i18n';
import { useSettingsStore } from '@n8n/stores/settings.store';
import { useRootStore } from '@n8n/stores/useRootStore';
import { TELEMETRY_EVENT } from '@n8n/telemetry';
import { onMounted, ref } from 'vue';

import { getMcpServersSettings, updateMcpServersSettings } from '../mcp-servers.api';

const i18n = useI18n();
const toast = useToast();
const telemetry = useTelemetry();
const rootStore = useRootStore();
const settingsStore = useSettingsStore();
const documentTitle = useDocumentTitle({
	releaseChannel: settingsStore.settings.releaseChannel,
});

const settings = ref<McpServersSettingsDto | null>(null);
const isLoading = ref(true);
const isSaving = ref(false);

function applySettings(value: McpServersSettingsDto) {
	settings.value = value;
	settingsStore.moduleSettings['mcp-servers'] = {
		...settingsStore.moduleSettings['mcp-servers'],
		enabled: value.enabled,
	};
}

async function loadSettings() {
	isLoading.value = true;
	try {
		applySettings(await getMcpServersSettings(rootStore.restApiContext));
	} catch (error) {
		toast.showError(error, i18n.baseText('settings.mcpServers.loadError'));
	} finally {
		isLoading.value = false;
	}
}

async function saveEnabled(enabled: boolean) {
	isSaving.value = true;
	try {
		const saved = await updateMcpServersSettings(rootStore.restApiContext, { enabled });
		applySettings(saved);
		telemetry.track(TELEMETRY_EVENT.CUSTOM_MCP_SERVERS.USER_TOGGLED_CUSTOM_MCP_SERVERS, {
			state: saved.enabled,
		});
	} catch (error) {
		toast.showError(error, i18n.baseText('settings.mcpServers.saveError'));
	} finally {
		isSaving.value = false;
	}
}

onMounted(async () => {
	documentTitle.set(i18n.baseText('settings.mcpServers'));
	await loadSettings();
});
</script>

<template>
	<N8nSettingsLayout :class="$style.layout" data-test-id="mcp-servers-settings">
		<N8nSettingsPageHeader
			:title="i18n.baseText('settings.mcpServers')"
			:description="i18n.baseText('settings.mcpServers.description')"
			:show-docs-link="false"
		>
			<template #titleTrailing>
				<N8nPreviewBadge size="xsmall" data-test-id="mcp-servers-preview-badge" />
				<N8nEnterpriseReadinessBadge
					v-if="settingsStore.isEnterprisePlan"
					size="xsmall"
					data-test-id="mcp-servers-enterprise-readiness-badge"
				/>
			</template>
		</N8nSettingsPageHeader>
		<N8nLoading2 v-if="isLoading" :rows="1" :shrink-last="false" />
		<N8nSettingsSection v-else-if="settings">
			<N8nSettingsRowGroup>
				<N8nSettingsEnableRow
					:title="i18n.baseText('settings.mcpServers.enable.label')"
					:description="i18n.baseText('settings.mcpServers.enable.description')"
					:enabled="settings.enabled"
					:disabled="isSaving"
					switch-test-id="mcp-servers-enable-toggle"
					@update:enabled="saveEnabled"
				/>
			</N8nSettingsRowGroup>
		</N8nSettingsSection>
		<N8nButton v-else variant="outline" @click="loadSettings">
			{{ i18n.baseText('generic.retry') }}
		</N8nButton>
	</N8nSettingsLayout>
</template>

<style lang="scss" module>
/* Collapse the layout's own top inset; the settings shell already pads the page top. */
.layout {
	padding-top: 0;
}
</style>
