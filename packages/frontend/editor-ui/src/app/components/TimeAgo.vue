<script lang="ts" setup>
import N8nTimeAgo from '@n8n/design-system/components/N8nTimeAgo';
import { useRootStore } from '@n8n/stores/useRootStore';

type Props = {
	date: string;
	capitalize?: boolean;
	live?: boolean;
};

withDefaults(defineProps<Props>(), {
	capitalize: false,
	live: false,
});

const rootStore = useRootStore();
</script>

<template>
	<N8nTimeAgo
		:date="date"
		:capitalize="capitalize"
		:locale="rootStore.defaultLocale"
		:live="live"
	/>
</template>
