<script lang="ts">
  import { goto } from "$app/navigation";

  interface product {
    id: string;
    name: string;
    price: number;
    inStock: boolean;
  }

  let products: product[] = [
    { id: "1", name: "mouse", price: "5.99", inStock: true },
    { id: "2", name: "keyboard", price: "10.99", inStock: true },
    { id: "3", name: "mouse pad", price: "3.99", inStock: false },
  ];

  function nextPage(){
    goto("lesson5");
  }
  console.log(products);
</script>

<table>
  <thead>
    <tr>
      <th>Product</th>
      <th>Price</th>
      <th>Stock</th>
    </tr>
  </thead>
  <tbody>
    {#each products as product (product.id)}
      <tr>
        <td>{product.name}</td>
        <td>{product.price}</td>
        <td>
          {#if product.inStock}
            <span>Advailable</span>
          {:else}
            <span> not Advailable</span>
          {/if}
        </td>
      </tr>
    {/each}
  </tbody>
</table>
<button onclick={nextPage}>Putting this all together</button>

<style>
  table {
    width: 100%;
    border-collapse: collapse;
  }

  th {
    padding: 16px 20px;
    text-align: left;
    font-weight: 600;
    letter-spacing: 0.5px;
  }

  td {
    padding: 14px 20px;
    border-bottom: 1px solid #e5e7eb;
    color: #374151;
  }
</style>
