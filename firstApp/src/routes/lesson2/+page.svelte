<script>
  import { goto } from "$app/navigation";
  let disabled = $state(true);
  let count = $state(0);
  let imageurl =
    "https://blog.hyper.io/content/images/size/w2000/2021/03/SvelteLogo.png";
  let message = "<strong>Helloworld</strong>";
  let price = 100;
  let loggedIn = $state(false);
  console.log(count);
  function addClick() {
    if (disabled === false) {
      count++;
      console.log(count);
    }
  }
  function nextPage() {
    goto("lesson3");
  }
</script>

<div class="flex flex-col items-center gap-4 mt-10">
  <div>
    <button
      {disabled}
      onclick={addClick}
      class="px-4 py-2 bg-blue-500 text-white rounded disabled:bg-gray-400"
      >Click me
    </button>

    <button
      onclick={() => (disabled = !disabled)}
      class="px-4 py-2 bg-green-700 text-white rounded">toggle</button
    >
  </div>
  <p class="px-4 py-2 bg-gray-400 text-white rounded w-[100px] text-center">
    Count: {count}
  </p>
  <img src={imageurl} alt="Svelte Logo" class=" h-32" />
  <p>{@html message}</p>
  <p>Discounted price: ${price * 0.9}</p>

  <div>
    <button
      onclick={() => (loggedIn = true)}
      class="px-4 py-2 bg-green-700 text-white rounded"
    >
      Login</button
    >
    <p>{loggedIn ? "Welcome back!!!" : "please log in"}</p>
  </div>
  <div>
    <button onclick={nextPage}> Next Page </button>
  </div>
</div>
