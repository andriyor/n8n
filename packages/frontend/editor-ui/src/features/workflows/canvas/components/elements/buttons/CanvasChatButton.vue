<script lang="ts" setup>
import N8nButton from '@n8n/design-system/components/N8nButton';
import { type ButtonProps } from '@n8n/design-system/types/button';

export type Props = Pick<ButtonProps, 'label' | 'variant'>;

defineProps<Props>();
</script>
<template>
	<N8nButton
		:label="label"
		size="large"
		icon="message-circle"
		:variant="variant"
		data-test-id="workflow-chat-button"
	/>
</template>
