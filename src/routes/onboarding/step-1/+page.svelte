<script lang="ts">
    import Navbar from "@components/Navbar.svelte";
    import app_img from "$lib/assets/mobile_app.png";
</script>

<Navbar>
    <div></div>
</Navbar>
<main class="grid grid-cols-[1.20fr_1fr] bg-[#0A0A0A] text-[#A3A3A3]">
    <section class="py-20 pl-40 pr-14 border-r border-[#262626] grid gap-16">
        <section>
            <div class="grid gap-6">
                <h1 class=" text-white text-5xl/tight font-semibold">Let's setup your Account</h1>
                <p class=" text-sm/normal font-normal pr-24">Islami bank is your all in one finance dashboard. Understand your company, track your expenses and be one step ahead.</p>
            </div>
    
            <section class="mt-9 max-w-90">
                <div class="flex flex-col gap-1.5 mb-4">
                    <label for="phone" class="text-sm/normal font-normal text-white">Phone Number</label>
                    <input class="border border-[#242424] rounded-sm p-2 w-full" type="text" name="phone" id="phone" placeholder="+880 1910568975" required>
                </div>
                <div class="flex flex-col gap-1.5 mb-4">
                    <label for="first_name" class="text-sm/normal font-normal text-white">First Name</label>
                    <input class="border border-[#242424] rounded-sm p-2 w-full" type="text" name="first_name" id="first_name" placeholder="Mokbul" required>
                </div>

                <div class="flex flex-col gap-1.5 mb-4">
                    <label for="last_name" class="text-sm/normal font-normal text-white">Last Name</label>
                    <input class="border border-[#242424] rounded-sm p-2 w-full" type="text" name="last_name" id="last_name" placeholder="Hossain" required>
                </div>

                <div class="grid gap-3 mt-4">
                    <a href="/onboarding/step-2" class="bg-[#A3FF64] text-[#0A0A0A] cursor-pointer transition-all duration-500 flex border text-sm font-medium tracking-tight w-full h-10 justify-center items-center rounded-sm">Get Started - 5 min Onboarding</a>
                    <a href="/onboarding/step-2" class="cursor-pointer border-[#232323] text-white transition-all duration-500 flex border text-sm font-medium tracking-tight w-full h-10 justify-center items-center rounded-sm">Talk with an expert</a>
                </div>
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
