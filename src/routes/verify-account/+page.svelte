<script lang="ts">
	import Navbar from '@components/Navbar.svelte';
    import illustration from "$lib/assets/confirm_email.png";
	import { page } from '$app/state';
</script>

<Navbar>
    <div></div>
</Navbar>

<main class="bg-[#0A0A0A] text-[#A3A3A3]">
    <section class=" py-20">
        <div class=" flex items-center justify-center w-full"><img class="max-w-110" src={illustration} alt="Illustration"></div>
        <div class="grid gap-6">
            <h1 class="text-white text-4xl/tight font-semibold max-w-102 text-center mx-auto">Please verify your email account.</h1>
            <p class=" text-base tracking-tight max-w-105 text-center mx-auto">We've sent a confirmation email to <a href="/onboarding/step-1" class="text-[#A3FF64] hover:underline underline-offset-2">{page.url.searchParams.get('email') ?? 'ey@example.com'}</a>. Click the highlighted link to verify your account ownership and continue with the application.</p>
        </div>
    </section>
    <div class="grid gap-2 text-center py-8">
        <p class="text-sm/normal font-normal text-[#535353]">It may take a few minutes for the email to arrive. Double check your spam folder.</p>
        <p class="text-sm/normal font-normal text-[#535353]">Didn't get it? <a href="/" class="underline underline-offset-2 text-white transition-colors duration-300">Resend Email</a></p>
    </div>
</main>

<svelte:head>
    <title>Verify Your Account</title>
</svelte:head>