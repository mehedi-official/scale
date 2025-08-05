<script lang="ts">
    import Navbar from "@components/Navbar.svelte";
    import app_img from "$lib/assets/mobile_app.png";
	import Card from "@components/Card.svelte";
	import { bank, crypto } from "@components/icons/Icons.svelte";
</script>

<Navbar>
    <div></div>
</Navbar>
<main class="grid grid-cols-[1.20fr_1fr] bg-[#0A0A0A] text-[#A3A3A3]">
    <section class="py-20 pl-40 pr-14 border-r border-[#262626] grid gap-16">
        <section>
            <div class="grid gap-6">
                <h1 class=" text-white text-5xl/tight font-semibold">Your All-in-One Financial Dashboard</h1>
                <p class=" text-sm/normal font-normal pr-24">Be able to connect multiple traditional bank accounts and crypto wallets to understand your finances and investment portfolio.</p>
            </div>
    
            <section class="mt-9 max-w-90 grid gap-6">
                <Card icon={crypto}>
                    {#snippet label()}
                        Connect Crypto Wallet
                    {/snippet}
                </Card>
                <div class="flex items-center gap-2 text-sm/normal font-normal select-none"><span class="h-[1px] bg-[#242424] flex w-full"></span> OR <span class="h-[1px] bg-[#242424] flex w-full"></span></div>
                <Card icon={bank}>
                    {#snippet label()}
                        Start with Bank Account
                    {/snippet}
                </Card>
            </section>
        </section>
    </section>
    <section class="grid items-center">
        <div class="flex justify-end py-6 px-8">
            <img src={app_img} alt="App demo">
        </div>
    </section>
</main>

<svelte:head>
    <title>Create an Account | Into Web3</title>
</svelte:head>