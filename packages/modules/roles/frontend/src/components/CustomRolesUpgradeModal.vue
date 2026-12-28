<script lang="ts" setup>
import N8nButton from '@n8n/design-system/components/N8nButton';
import N8nDialog from '@n8n/design-system/components/N8nDialog/Dialog.vue';
import N8nDialogBody from '@n8n/design-system/components/N8nDialog/DialogBody.vue';
import N8nDialogFooter from '@n8n/design-system/components/N8nDialog/DialogFooter.vue';
import N8nLink from '@n8n/design-system/components/N8nLink';
import N8nText from '@n8n/design-system/components/N8nText';
import { useI18n } from '@n8n/i18n';
import { I18nT } from 'vue-i18n';
import { useBasePageRedirectionHelper } from '@n8n/stores/composables/useBasePageRedirectionHelper';
import { CUSTOM_ROLES_DOCS_URL } from '../roles.constants';

defineOptions({ inheritAttrs: false });

const visible = defineModel<boolean>();
const i18n = useI18n();
const { goToUpgrade } = useBasePageRedirectionHelper();

const onViewPlans = async () => {
	await goToUpgrade('custom-roles-selector', 'upgrade-custom-roles');
	visible.value = false;
};
</script>

<template>
	<N8nDialog
		v-model:open="visible"
		size="medium"
		:header="i18n.baseText('projects.settings.role.upgrade.title')"
	>
		<N8nDialogBody>
			<N8nText tag="p" size="medium">
				<I18nT keypath="projects.settings.role.upgrade.custom.body" tag="span">
					<template #documentation>
						<N8nLink :href="CUSTOM_ROLES_DOCS_URL" :new-window="true">{{
							i18n.baseText('generic.documentation')
						}}</N8nLink>
					</template>
				</I18nT>
			</N8nText>
		</N8nDialogBody>
		<N8nDialogFooter>
			<N8nButton variant="outline" @click="visible = false">
				{{ i18n.baseText('generic.cancel') }}
			</N8nButton>
			<N8nButton variant="solid" @click="onViewPlans">
				{{ i18n.baseText('projects.settings.role.upgrade.custom.viewPlans') }}
			</N8nButton>
		</N8nDialogFooter>
	</N8nDialog>
</template>
