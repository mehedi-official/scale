<script lang="ts">
	import { checkbox } from "@components/icons/Icons.svelte";
    import Navbar from "@components/Navbar.svelte";
    import dashboard_img from "$lib/assets/dashboard_bg.png";
    import avatar_01 from "$lib/assets/avatar_01.png";
    import avatar_02 from "$lib/assets/avatar_02.png";
    import avatar_03 from "$lib/assets/avatar_03.png";
    import avatar_04 from "$lib/assets/avatar_04.png";
	import { goto } from "$app/navigation";

    let email = $state("");

    let isValidEmail = $derived(validateEmail(email))

    function validateEmail(text: string) {
        return /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/.test(text)
    }


	async function handleContinue(email: string) {
		if (!isValidEmail) return;

        await goto(`/verify-account?email=${email}`);
	}
</script>

<Navbar />
<main class="grid grid-cols-[1.25fr_1fr] bg-[#0A0A0A] text-[#A3A3A3]">
    <section class="py-20 pl-40 pr-14 border-r border-[#262626] grid gap-16">
        <section>
            <div class="grid gap-6">
                <h1 class=" text-white text-5xl/tight font-semibold">Scale your company into Web3</h1>
                <p class=" text-sm/normal font-normal pr-24">Islami bank is your all in one finance dashboard. Understand your company, track your expenses and be one step ahead.</p>
            </div>
    
            <section class="mt-9 max-w-90">
                <div class="flex flex-col gap-1.5 mb-4">
                    <label for="email" class="text-sm/normal font-normal text-white">Email Address <span class="text-[#459A07]">*</span></label>
                    <input class="border border-[#242424] rounded-sm p-2 w-full" type="email" name="email" id="email" bind:value={email} required>
                </div>

                <button onclick={() => handleContinue(email)} disabled={!isValidEmail} class={[isValidEmail ? "bg-[#A3FF64] border-[#bg-[#A3FF64]] text-[#0A0A0A] cursor-pointer" : "bg-[#141414] border-[#232323] text-[#535353] cursor-not-allowed", " transition-all duration-500 flex border text-sm font-medium tracking-tight w-full h-10 justify-center items-center rounded-sm"]}>Continue</button>
            </section>
        </section>

        <section class="grid gap-14">
            <article class="grid gap-5">
                <div class="flex items-center select-none">
                    <span class="w-8 h-8 rounded-full bg-gray-500 overflow-hidden border-2 border-[#0A0A0A]"><img src={avatar_01} alt="Avatar 01"></span>
                    <span class="w-8 h-8 -ml-2 rounded-full bg-gray-500  overflow-hidden border-2 border-[#0A0A0A]"><img src={avatar_02} alt="Avatar 01"></span>
                    <span class="w-8 h-8 -ml-2 rounded-full bg-gray-500  overflow-hidden border-2 border-[#0A0A0A]"><img src={avatar_03} alt="Avatar 01"></span>
                    <span class="w-8 h-8 -ml-2 rounded-full bg-gray-500  overflow-hidden border-2 border-[#0A0A0A]"><img src={avatar_04} alt="Avatar 01"></span>
                </div>
                <div class="flex items-center gap-2">
                    <span>{@render checkbox()}</span>
                    <p class="text-sm/[14px] font-normal">No personal credit checks - Instant Approval</p>
                </div>
            </article>
    
            <p class="text-sm/normal font-normal text-[#535353]">© {new Date().getFullYear()} Islami Bank. "Islami Bank," "Islami bank" and the Islami bank logo are trademarks of the company.The Islami Bank Visa Commercial Card and the Islami Bank Visa Corporate Card are issued by Metabank (Members FDIC), respectively. Please visit our <a href="/" class="underline underline-offset-2 hover:text-white transition-colors duration-300">Terms of Service</a> for more details.</p>
        </section>
    </section>
    <section class="grid items-center">
        <div class="flex justify-end">
            <img src={dashboard_img} alt="Dashboard demo">
        </div>
    </section>
</main>

<svelte:head>
    <title>Create an Account | Into Web3</title>
</svelte:head>
