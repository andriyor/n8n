<script setup lang="ts">
import N8nButton from '@n8n/design-system/components/N8nButton';
import N8nCheckbox from '@n8n/design-system/v2/components/Checkbox/Checkbox.vue';
import N8nDialog from '@n8n/design-system/components/N8nDialog/Dialog.vue';
import N8nDialogBody from '@n8n/design-system/components/N8nDialog/DialogBody.vue';
import N8nDialogDescription from '@n8n/design-system/components/N8nDialog/DialogDescription.vue';
import N8nDialogFooter from '@n8n/design-system/components/N8nDialog/DialogFooter.vue';
import N8nLink from '@n8n/design-system/components/N8nLink';
import { useI18n } from '@n8n/i18n';
import { I18nT } from 'vue-i18n';

import { useWorkflowReviewDialogPreferences } from '@/features/workflow-reviews/composables/useWorkflowReviewDialogPreferences';
import { WORKFLOW_REVIEW_REQUESTS_VIEW } from '@/features/workflow-reviews/constants';

defineProps<{
	open: boolean;
	workflowReviewRequestId: string;
}>();

const emit = defineEmits<{
	'update:open': [value: boolean];
}>();

const i18n = useI18n();
const { submittedDialogDismissed } = useWorkflowReviewDialogPreferences();
</script>

<template>
	<N8nDialog
		:open="open"
		size="medium"
		:header="i18n.baseText('workflowReviews.submitted.title')"
		@update:open="emit('update:open', $event)"
	>
		<N8nDialogBody>
			<N8nDialogDescription data-test-id="workflow-review-submitted-dialog">
				<I18nT keypath="workflowReviews.submitted.description" tag="span" scope="global">
					<template #submission>
						<N8nLink
							:to="{
								name: WORKFLOW_REVIEW_REQUESTS_VIEW,
								params: { reviewId: workflowReviewRequestId },
							}"
						>
							{{ i18n.baseText('workflowReviews.submitted.description.submission') }}
						</N8nLink>
					</template>
				</I18nT>
			</N8nDialogDescription>
		</N8nDialogBody>
		<N8nDialogFooter :class="$style.footer">
			<N8nCheckbox
				v-model="submittedDialogDismissed"
				data-test-id="workflow-review-submitted-dont-show-again"
				:class="$style.dontShowAgain"
			>
				<template #label> {{ i18n.baseText('generic.dontShowAgain') }}</template>
			</N8nCheckbox>
			<N8nButton
				data-test-id="workflow-review-submitted-got-it-button"
				@click="emit('update:open', false)"
			>
				{{ i18n.baseText('workflowReviews.submitted.gotIt') }}
			</N8nButton>
		</N8nDialogFooter>
	</N8nDialog>
</template>

<style lang="scss" module>
.footer {
	align-items: center;
	justify-content: space-between;
}

.dontShowAgain {
	:deep(label) {
		color: var(--text-color--subtler);
	}
}
</style>
