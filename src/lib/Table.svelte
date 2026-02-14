<script>
	// This tells the component to expect a prop named 'rows'.
	// We default it to an empty array [] if nothing is passed to prevent errors.
	let { rows = [] } = $props();
</script>

<h2>Project Table</h2>
<table>
	<thead>
		<tr>
			<th>Name</th>
			<th>Description</th>
			<th>Technology Used</th>
		</tr>
	</thead>
	<tbody>
		{#each rows as row}
			<tr>
				<td>{row.col1}</td>
				<td>{row.col2}</td>
				<td>{row.col3}</td>
			</tr>
		{/each}
	</tbody>
</table>

<style>
	table {
		width: 100%;
		border-collapse: collapse;
		margin-top: 1rem;
	}
	th,
	td {
		border: 1px solid #ccc;
		padding: 8px;
		text-align: left;
	}
    h2{
        margin-top: 1rem;
        text-align: center;
        font-size: 1.5rem;
        font-weight: bold;
    }
</style>
