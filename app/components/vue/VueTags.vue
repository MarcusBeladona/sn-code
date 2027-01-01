<script setup>
	defineProps({
		list: { type: Array, default: () => [] },
	})
</script>

<template>
	<span v-if="list.length" class="flex flex-wrap gap-1">
		<span v-for="(tag, index) in list" :key="`${tag}-${index}`">
			<span class="px-2 border border-base-300 flex rounded-full h-6 items-center">
				<p class="text-overline uppercase">{{ tag }}</p>
			</span>
		</span>
	</span>
</template>
