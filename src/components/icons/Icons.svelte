<script module>
    export { logo, star, checkbox, arrow_right, bank, crypto }
</script>

{#snippet logo()}
    <svg width="18" height="18" viewBox="0 0 18 18" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M8 0H17.5L9 9H0L8 0Z" fill="#A3FF64"/>
        <path d="M9 9H17.5L9 18H0.5L9 9Z" fill="#A3FF64"/>
    </svg>    
{/snippet}

{#snippet star()}
    <svg width="14" height="14" viewBox="0 0 14 14" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M7 0L8.21487 4.47729L12.4728 2.63557L9.7298 6.37694L13.8245 8.55765L9.18913 8.74577L10.0372 13.3068L7 9.8L3.96281 13.3068L4.81087 8.74577L0.175505 8.55765L4.2702 6.37694L1.52718 2.63557L5.78513 4.47729L7 0Z" fill="#4F4F4F"/>
    </svg>    
{/snippet}

{#snippet checkbox()}
    <svg width="14" height="14" viewBox="0 0 14 14" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect width="14" height="14" rx="7" fill="#767676"/>
        <path d="M10.3332 4.5L5.74984 9.08333L3.6665 7" stroke="black" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>    
{/snippet}

{#snippet arrow_right()}
    <svg width="10" height="10" viewBox="0 0 10 10" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M3.7124 8.30001L6.42907 5.58335C6.7499 5.26251 6.7499 4.73751 6.42907 4.41668L3.7124 1.70001" stroke="#AEFF7B" stroke-width="1.5" stroke-miterlimit="10" stroke-linecap="square" stroke-linejoin="round"/>
    </svg>    
{/snippet}

{#snippet bank()}
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M22 19V22H2V19C2 18.45 2.45 18 3 18H21C21.55 18 22 18.45 22 19Z" fill="#0A0A0A" stroke="#0A0A0A" stroke-width="1.5" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round"/>
        <path d="M7 11H5V18H7V11Z" fill="#0A0A0A"/>
        <path d="M11 11H9V18H11V11Z" fill="#0A0A0A"/>
        <path d="M15 11H13V18H15V11Z" fill="#0A0A0A"/>
        <path d="M19 11H17V18H19V11Z" fill="#0A0A0A"/>
        <path d="M23 22.75H1C0.59 22.75 0.25 22.41 0.25 22C0.25 21.59 0.59 21.25 1 21.25H23C23.41 21.25 23.75 21.59 23.75 22C23.75 22.41 23.41 22.75 23 22.75Z" fill="#0A0A0A"/>
        <path d="M21.37 5.74984L12.37 2.14984C12.17 2.06984 11.83 2.06984 11.63 2.14984L2.63 5.74984C2.28 5.88984 2 6.29984 2 6.67984V9.99984C2 10.5498 2.45 10.9998 3 10.9998H21C21.55 10.9998 22 10.5498 22 9.99984V6.67984C22 6.29984 21.72 5.88984 21.37 5.74984ZM12 8.49984C11.17 8.49984 10.5 7.82984 10.5 6.99984C10.5 6.16984 11.17 5.49984 12 5.49984C12.83 5.49984 13.5 6.16984 13.5 6.99984C13.5 7.82984 12.83 8.49984 12 8.49984Z" fill="#0A0A0A"/>
    </svg>
{/snippet}

{#snippet crypto()}
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M22 7.55039C22 8.21039 21.46 8.75039 20.8 8.75039H3.2C2.54 8.75039 2 8.21039 2 7.55039V7.54039C2 5.25039 3.85 3.40039 6.14 3.40039H17.85C20.14 3.40039 22 5.26039 22 7.55039Z" fill="#0A0A0A"/>
        <path d="M2 11.45V16.46C2 18.75 3.85 20.6 6.14 20.6H17.85C20.14 20.6 22 18.74 22 16.45V11.45C22 10.79 21.46 10.25 20.8 10.25H3.2C2.54 10.25 2 10.79 2 11.45ZM8 17.25H6C5.59 17.25 5.25 16.91 5.25 16.5C5.25 16.09 5.59 15.75 6 15.75H8C8.41 15.75 8.75 16.09 8.75 16.5C8.75 16.91 8.41 17.25 8 17.25ZM14.5 17.25H10.5C10.09 17.25 9.75 16.91 9.75 16.5C9.75 16.09 10.09 15.75 10.5 15.75H14.5C14.91 15.75 15.25 16.09 15.25 16.5C15.25 16.91 14.91 17.25 14.5 17.25Z" fill="#0A0A0A"/>
    </svg>
{/snippet}