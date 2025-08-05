<script lang="ts">
    let { icon, label } = $props();
</script>

<section class="pt-6 px-12 pb-4 grid gap-6 border rounded-md justify-items-center border-[#242424] cursor-pointer bg-[#0A0A0A] hover:bg-[#0F0F0F]">
    <div class="rounded-full bg-[#A3FF64] flex items-center justify-center w-fit p-4">
        {@render icon()}
    </div>
    <p class="text-sm/normal font-normal text-white">{@render label()}</p>
</section>