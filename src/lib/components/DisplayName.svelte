<script lang="ts">
	let name = 'Emman';
	let src = 'https://picsum.photos/250/300';
	let bio = 'Hello, I <b>hate</b> this';

	let firstName = $state('Emman');
	let lastName = $state('Catig');
	let username = $state('emmas');

	let fullName = $derived.by(() => {
		console.log('DERIVED');
		return `${firstName} ${lastName}`;
	});

	$effect(() => {
		if (username || fullName) {
			console.log('EFFECT');
		}
	});

	function handleButton() {
		console.log(fullName);
	}
</script>

<h1>{username || fullName}</h1>
<h1>{username}</h1>
<input type="text" bind:value={firstName} />
<input type="text" bind:value={lastName} />
<input type="text" bind:value={username} />
<button onclick={handleButton}>Get Fullname</button>

<!-- <img {src} alt="This is {name}" /> -->
<!-- <p>{@html bio}</p> -->

<style>
	h1 {
		color: red;
	}
</style>
