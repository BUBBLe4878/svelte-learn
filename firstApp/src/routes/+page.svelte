<script lang="ts">
  import { goto } from "$app/navigation";

  let name = "hello world";
  let count = $state(0);

  $effect(() => {
    console.log("count was clicked new count is:" + count);
  });

  let doubleCount = $derived(count * 2);

  function reset() {
    count = 0;
  }

  function nextPage() {
    goto("lesson2");
  }
</script>

<button on:click={() => count++}>add count</button>
<br />
<button on:click={reset}>reset</button>

<p>{name}</p>
<p>count: {count}</p>
<p>double count: {doubleCount}</p>

<button on:click={nextPage}>
	Next Page
</button>
