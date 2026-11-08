<script lang="ts">
	type Props = {
		class?: string;
		displayName: string;
		avatarUrl: string | null;
	};
	let { displayName, avatarUrl, class: className = '' }: Props = $props();

	let imageFailed = $state(false);

	const initials = $derived.by(() => {
		return displayName
			.trim()
			.split(/\s+/)
			.slice(0, 2)
			.map((part: string) => part[0])
			.join('')
			.toUpperCase();
	});
</script>

<div
	class="shrink-0 size-8 rounded-full overflow-hidden select-none block hover:opacity-90 transition-opacity hover:no-underline! {className}"
>
	{#if avatarUrl && !imageFailed}
		<img
			src={avatarUrl}
			alt={displayName}
			class="w-full h-full object-cover"
			onerror={() => (imageFailed = true)}
		/>
	{:else}
		<div class="w-full h-full flex-center bg-slate-400 text-white text-xs font-semibold">
			{initials}
		</div>
	{/if}
</div>
