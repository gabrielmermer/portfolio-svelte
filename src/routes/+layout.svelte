<script>
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>



<nav class="fixed top-4 left-20 right-20 z-50 bg-white/60 backdrop-filter backdrop-blur-lg shadow-md rounded-full shadow-md">
  <div class="max-w-7xl mx-auto px-2 sm:px-6 lg:px-8">
    <div class="flex items-center justify-between h-16">
      <!-- Left: Name/Logo -->
      <div class="flex-shrink-0">
		<div class="flex items-center">
			<div class="bg-indigo-8 rounded-4xl w-11 h-11 mr-1 flex items-center justify-center">
				<a href="/" class="font-talisman text-grey-1">GM</a>
			</div>
			<div class="bg-indigo-8 rounded-4xl w-5 h-5 mr-1"></div>
			<div class="bg-indigo-8 rounded-4xl w-3 h-3"></div>
		</div>
        
      </div>
      <!-- Right: Navigation Links -->
      <div class="flex space-x-8">
        <a href="#about" class="text-gray-700 hover:text-gray-900 font-medium">About</a>
        <a href="#projects" class="text-gray-700 hover:text-gray-900 font-medium">Projects</a>
        <a href="#contact" class="text-gray-700 hover:text-gray-900 font-medium">Contact</a>
      </div>
    </div>
  </div>
</nav>
{@render children()}
