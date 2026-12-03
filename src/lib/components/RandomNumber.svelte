<script lang="ts">
	import { onDestroy, onMount, tick, untrack } from 'svelte';

	let randomNumber = $state(0);
	let doubleRandomNumber = $derived(randomNumber * 2);
	function generateRandomNumber() {
		randomNumber = Math.floor(Math.random() * 10);
		history.push(randomNumber);
	}

	let history: number[] = $state([untrack(() => randomNumber)]);
	let historyPTag: HTMLParagraphElement;

	onMount(() => {
		console.log('the component has mounted');
		return () => {
			console.log('the components has unmounted');
		};
	});

	onDestroy(() => {
		console.log('the component is destroyed');
	});

	$effect.pre(() => {
		history.length;
		console.log('$effect', historyPTag?.innerHTML);
		tick().then(() => {
			console.log('After Tick', historyPTag?.innerHTML);
		});
	});

	$effect(() => {
		history.length;
		console.log('$effect', historyPTag.innerHTML);
	});
</script>

<h2>Random number is: {randomNumber}</h2>
<h2>Double Random Number is: {doubleRandomNumber}</h2>
<p bind:this={historyPTag}>History: {history}</p>
<button onclick={generateRandomNumber}>Generate Random Number</button>
