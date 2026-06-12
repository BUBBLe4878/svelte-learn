<script lang="ts">
  import { goto } from "$app/navigation";

  let isLoading: boolean = $state(true);
  type userRolls = "admin" | "editor" | "subscriber" | "user" | "error";
  let userRole: userRolls = $state("admin");
  const roles: UserRole[] = ["admin", "editor", "subscriber", "user", "error"];
  let errorMessage: string | boolean = "db connection failed";

  function changeUser() {
    const currentIndex = roles.indexOf(userRole);
    userRole = roles[(currentIndex + 1) % roles.length];
  }

  function nextPage() {
    goto("lesson4");
  }

  setTimeout(() => {
    isLoading = false;
  }, 4000);
</script>

<div class="flex justify-center items-center h-screen">
  <div class="text-center">
    {#if isLoading == true}
      <p>Loading...</p>
    {/if}

    {#if isLoading == false}
      <p>Data loaded<br /> data</p>
    {/if}
  </div>
</div>
<hr />
<button onclick={changeUser}>Change user</button>
{#if !errorMessage}
  <div>{errorMessage}</div>
{:else if userRole === "admin"}
  <div>
    <h1>Admin controls</h1>
    <button>delete user</button>
    <button>edit user</button>
  </div>
{:else if userRole === "editor"}
  <div>
    <h1>EDITOR tools</h1>
    <button>publish artical</button>
    <button>edit article</button>
  </div>
{:else if userRole === "subscriber"}
  <div>
    <h1>subscriber stuff</h1>
    <button>watch vids</button>
  </div>
{:else if userRole === "user"}
  <div>
    <h1>use the errr</h1>
  </div>
{:else}
  <div class="error">
    Error: Unknown role "{userRole}"
  </div>
{/if}

<button onclick= {nextPage} >Next Page</button>
