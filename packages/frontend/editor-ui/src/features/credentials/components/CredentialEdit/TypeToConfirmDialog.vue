<script setup lang="ts">
import { computed, ref, watch } from 'vue';

import N8nButton from '@n8n/design-system/components/N8nButton';
import N8nDialog from '@n8n/design-system/components/N8nDialog/Dialog.vue';
import N8nDialogBody from '@n8n/design-system/components/N8nDialog/DialogBody.vue';
import N8nDialogDescription from '@n8n/design-system/components/N8nDialog/DialogDescription.vue';
import N8nDialogFooter from '@n8n/design-system/components/N8nDialog/DialogFooter.vue';
import N8nInput from '@n8n/design-system/components/N8nInput/Input.vue';
import N8nInputLabel from '@n8n/design-system/components/N8nInputLabel';
import { useI18n } from '@n8n/i18n';

const props = withDefaults(
	defineProps<{
		open: boolean;
		title: string;
		message: string;
		confirmLabel: string;
		// The exact word the user must type to enable the confirm button (e.g. "delete").
		confirmKeyword: string;
		loading?: boolean;
	}>(),
	{ loading: false },
);

const emit = defineEmits<{
	confirm: [];
	'update:open': [value: boolean];
}>();

const i18n = useI18n();
const typed = ref('');

const canConfirm = computed(() => typed.value.trim() === props.confirmKeyword);

// Reset the field each time the dialog re-opens so a previous attempt doesn't
// leave the confirm button enabled.
watch(
	() => props.open,
	(open) => {
		if (open) typed.value = '';
	},
);

function onConfirm(): void {
	if (!canConfirm.value || props.loading) return;
	emit('confirm');
}

function close(): void {
	emit('update:open', false);
}
</script>

<template>
	<N8nDialog
		:open="open"
		:header="title"
		size="medium"
		stacked
		data-test-id="credential-type-to-confirm-dialog"
		@update:open="emit('update:open', $event)"
	>
		<N8nDialogBody>
			<N8nDialogDescription>{{ message }}</N8nDialogDescription>
			<N8nInputLabel
				:label="
					i18n.baseText('credentialEdit.credentialEdit.confirmMessage.typeToConfirm', {
						interpolate: { keyword: confirmKeyword },
					})
				"
			>
				<N8nInput
					v-model="typed"
					data-test-id="credential-type-to-confirm-input"
					@keyup.enter="onConfirm"
				/>
			</N8nInputLabel>
		</N8nDialogBody>
		<N8nDialogFooter>
			<N8nButton
				variant="outline"
				:label="i18n.baseText('generic.cancel')"
				data-test-id="credential-type-to-confirm-cancel"
				@click="close"
			/>
			<N8nButton
				variant="destructive"
				:label="confirmLabel"
				:disabled="!canConfirm"
				:loading="loading"
				data-test-id="credential-type-to-confirm-button"
				@click="onConfirm"
			/>
		</N8nDialogFooter>
	</N8nDialog>
</template>
