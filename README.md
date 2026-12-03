# Blazor DataGrid — Customize Background Color for Particular Column

A sample Blazor application demonstrating how to customize the background color of a particular column in the exported Excel file of the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component in a Blazor server-side application.

## Overview

This sample displays a DataGrid with 75 generated orders. When the grid is exported to Excel using the toolbar, the `ExcelQueryCellInfoEvent` is used to set the background color of the **Customer Name** cells based on the customer ID value.

## Features

- **Excel Export** — Export the DataGrid data using the `ExcelExport` toolbar item
- **Custom Cell Background Color** — Apply a different background color to the Customer Name column in the exported file with the `ExcelQueryCellInfoEvent` event
- **Sorting and Paging** — Sort columns and navigate the data with built-in paging
- **Formatted Columns** — Date and currency formatting for the Order Date and Freight columns
- **Blazor Server Architecture** — Interactive server rendering with the Fluent 2 theme

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizeBackgroundColor.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizeBackgroundColor.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**:

* https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started-with-server-app
* https://blazor.syncfusion.com/documentation/datagrid/excel-exporting

**Live example**:

* https://blazor.syncfusion.com/demos/datagrid/excel-exporting?theme=fluent2
