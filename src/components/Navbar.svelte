<script>
	import { arrow_right, logo, star } from "./icons/Icons.svelte";
    let { children } = $props();
</script>

<nav class="flex items-center justify-between bg-[#0A0A0A] py-6 px-8 border-b border-[#262626] text-[#A6A6A6]">
    <div class="flex items-center gap-3.5">
        <div><a href="/">{@render logo()}</a></div>
        <div>{@render star()}</div>
        <p class=" text-sm/[14px]">Corporate Cards</p>
    </div>
    {#if children}
        {@render children?.()}
    {:else}
        <div class="flex items-center gap-3 text-sm/[14px]">
            <p>Already have an account?</p>
            <p class="flex items-center gap-2 link cursor-pointer">
                <a href="/" class="text-white font-medium">Sign in</a>
                <span class="transition-all duration-300">{@render arrow_right()}</span>
            </p>
        </div>
    {/if}
</nav>

<style>
    .link:hover a {
        text-decoration: underline;
        text-underline-offset: 3px;
    }

    .link:hover span {
        transform: translateX(2px)
    }
</style>