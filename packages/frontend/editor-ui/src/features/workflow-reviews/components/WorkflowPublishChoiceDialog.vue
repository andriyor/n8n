<script setup lang="ts">
import N8nButton from '@n8n/design-system/components/N8nButton';
import N8nCheckbox from '@n8n/design-system/v2/components/Checkbox/Checkbox.vue';
import N8nDialog from '@n8n/design-system/components/N8nDialog/Dialog.vue';
import N8nDialogBody from '@n8n/design-system/components/N8nDialog/DialogBody.vue';
import N8nDialogDescription from '@n8n/design-system/components/N8nDialog/DialogDescription.vue';
import N8nDialogFooter from '@n8n/design-system/components/N8nDialog/DialogFooter.vue';
import { useI18n } from '@n8n/i18n';

import { useWorkflowReviewDialogPreferences } from '@/features/workflow-reviews/composables/useWorkflowReviewDialogPreferences';

defineProps<{
	open: boolean;
}>();

const emit = defineEmits<{
	'update:open': [value: boolean];
	publish: [];
	'submit-for-review': [];
}>();

const i18n = useI18n();
const { publishChoiceDismissed } = useWorkflowReviewDialogPreferences();

const choosePublish = () => {
	emit('update:open', false);
	emit('publish');
};

const chooseReview = () => {
	emit('update:open', false);
	emit('submit-for-review');
};
</script>

<template>
	<N8nDialog
		:open="open"
		size="medium"
		:header="i18n.baseText('workflowReviews.publishChoice.title')"
		@update:open="emit('update:open', $event)"
	>
		<N8nDialogBody>
			<N8nDialogDescription>
				{{ i18n.baseText('workflowReviews.publishChoice.description') }}
			</N8nDialogDescription>
		</N8nDialogBody>
		<N8nDialogFooter data-test-id="workflow-publish-choice-dialog" :class="$style.footer">
			<N8nCheckbox
				v-model="publishChoiceDismissed"
				data-test-id="workflow-publish-choice-dont-show-again"
				:class="$style.dontShowAgain"
			>
				<template #label> {{ i18n.baseText('generic.dontShowAgain') }}</template>
			</N8nCheckbox>
			<div :class="$style.actions">
				<N8nButton
					variant="outline"
					data-test-id="workflow-submit-for-review-choice-button"
					@click="chooseReview"
				>
					{{ i18n.baseText('workflowReviews.publishChoice.submitForReview') }}
				</N8nButton>
				<N8nButton data-test-id="workflow-publish-choice-button" @click="choosePublish">
					{{ i18n.baseText('workflowReviews.publishChoice.publish') }}
				</N8nButton>
			</div>
		</N8nDialogFooter>
	</N8nDialog>
</template>

<style lang="scss" module>
.footer {
	align-items: center;
	justify-content: space-between;
}

.actions {
	display: flex;
	gap: var(--spacing--2xs);
}

.dontShowAgain {
	:deep(label) {
		color: var(--text-color--subtler);
	}
}
</style>
