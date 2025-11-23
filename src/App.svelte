<script>
  let name = 'partner';
</script>

<main class="flex flex-col items-center justify-center min-h-screen bg-gray-100 p-4">
  <div class="bg-white p-8 rounded-xl shadow-2xl border-4 border-yellow-600 max-w-sm w-full transition transform hover:scale-[1.02] duration-300">
    <!-- Hillbilly/Western Style Card -->
    <h1 class="text-4xl font-extrabold text-red-700 uppercase mb-4 tracking-wider">
      Hello there, {name}!
    </h1>
    <p class="text-lg text-gray-800 font-serif border-t pt-4 mt-4">
      This here is the plain Svelte "Hello World" ya asked for, all set to ride the cloud.
    </p>
    <p class="mt-2 text-sm text-gray-500">
      (The build script will turn this into lightning-fast static files!)
    </p>
  </div>
</main>

<!-- Tailwind is assumed to be available or built-in via Vite setup -->
<style>
  /* You typically don't need much <style> when using Tailwind */
  main {
    font-family: 'Inter', sans-serif;
  }
</style>