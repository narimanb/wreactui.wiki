# Import

```js
import {
  TableContainer,
  Table,
  TableHeader,
  TableBody,
  TableRow,
  TableCell,
} from '@narimanb/wreactui'
```

# Complete example

I think you'll understand better the following sections with a complete, contextualized example.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/2a6ac20a-32c6-4565-a528-b587fad3edf5)

> Code
```js
<TableContainer>
  <Table>
    <TableHeader>
      <TableRow>
        <TableCell>Client</TableCell>
        <TableCell>Amount</TableCell>
        <TableCell>Status</TableCell>
      </TableRow>
    </TableHeader>
    <TableBody>
      <TableRow>
        <TableCell>
          <div className="flex items-center text-sm">
            <Avatar src="/img/avatar-1.jpg" alt="Judith" />
            <span className="font-semibold ml-2">Judith Ipsum</span>
          </div>
        </TableCell>
        <TableCell>
          <span className="text-sm">$ 534.87</span>
        </TableCell>
        <TableCell>
          <Badge type="success">success</Badge>
        </TableCell>
      </TableRow>
    </TableBody>
    <TableFooter>
	<TableRow>
	   <TableCell colSpan={3}>
		<Pagination
		    totalResults={1}
		    resultsPerPage={1}
		    onChange={() => {}}
		    label="Table navigation"
	         />
	   </TableCell>
	</TableRow>
     </TableFooter>
  </Table>  
</TableContainer>
```

# Table container

The `TableContainer` is responsible for containing the entire table inside borders and keeps it responsible. In smaller screens, the table will gently show a horizontal scroll.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/92261b8c-3477-4819-8306-175afd0b76c5)

> Code
```js
<TableContainer>Table content goes here</TableContainer>
```

# Table

The `Table` is exaclty the `table` element, and you won't find it's styles in the `defaultTheme` because they are just the minimum necessary for it to work well inside the container.

> Code
```js
<TableContainer>
  <Table>Table always sits inside the container</Table>
</TableContainer>
```

# Table header

The `TableHeader` is the `thead` element with specific styles added to create a unique header for tables. This is where you place column titles.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/cf7060e3-8f36-4e99-a30d-bf121ba8afd6)

> Code
```js
<TableContainer>
  <Table>
    <TableHeader>
      <TableRow>
        <TableCell>Name</TableCell>
        <TableCell>Address</TableCell>
      </TableRow>
    </TableHeader>
  </Table>
</TableContainer>
```

# Table body

The `TableBody` is the `tbody` element with specific styles added to create unique table styles, like the division between rows. This is where you place general table data rows.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/96452b7d-48a6-4911-bf15-fee8f9f5edd5)

> Code
```js
<TableContainer>
  <Table>
    <TableBody>
      <TableRow>
        <TableCell>SpongeBob</TableCell>
        <TableCell>124 Conch Street</TableCell>
      </TableRow>
    </TableBody>
  </Table>
</TableContainer>
```

# Table row

The `TableRow` maps to the `tr` element and just apply minimum text styles. This is where you place table cells.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/44e52a4c-226d-4d19-b358-8a0d69095047)

> Code
```js
<TableContainer>
  <Table>
    <TableBody>
      <TableRow>
        <TableCell>SpongeBob</TableCell>
        <TableCell>124 Conch Street</TableCell>
      </TableRow>
      <TableRow>
        <TableCell>Patrick</TableCell>
        <TableCell>120 Conch Street</TableCell>
      </TableRow>
    </TableBody>
  </Table>
</TableContainer>
```

# Table cell

The `TableCell` is responsible for the `td` element and also just apply bare minimum styles. This is the smaller piece of a table and you should put all your data inside it.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/cb9044df-e72a-4fd3-91c9-e3ae68d5fe25)

> Code
```js
<TableContainer>
  <Table>
    <TableBody>
      <TableRow>
        <TableCell>SpongeBob</TableCell>
        <TableCell>124 Conch Street</TableCell>
      </TableRow>
    </TableBody>
  </Table>
</TableContainer>
```

# Table footer

The `TableFooter` placing it inside the `Table` component.

In the vast majority of the cases where this component is needed, is to offer a `Pagination` component for the table.

Read `Pagination` docs for more.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/866b7806-5288-4663-9c8c-6c9c011c9c73)

> Code
```js
<TableContainer>
  <Table>
    <TableFooter>
	<TableRow>
	   <TableCell>
		<Pagination
		    totalResults={1}
		    resultsPerPage={1}
		    onChange={() => {}}
		    label="Table navigation"
		 />
	    </TableCell>
	</TableRow>
     </TableFooter>
  </Table>
</TableContainer>
```





