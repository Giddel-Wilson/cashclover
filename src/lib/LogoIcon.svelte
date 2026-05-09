<script lang="ts">
	let { class: className = '', ...rest } = $props();
    import logo from '$lib/assets/favicon.png';
</script>

<img src={logo} alt="Cashclover Logo" class={className} {...rest} />
