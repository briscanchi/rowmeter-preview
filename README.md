# RowMeter

RowMeter summarizes CSV exports before you import them into a spreadsheet.
A column profile highlights missing values and rows with unexpected field counts.

## Download

| Platform | Archive | Link |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/rowmeter-windows.zip) |
| macOS | zip | [Download](../../releases/latest/download/rowmeter-macos.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/rowmeter-linux.tar.gz) |

Select the archive for your platform and unpack it into a writable folder.

## What's New

The proposed first version distinguishes blank cells from numeric zeroes.
It also lets you decide whether the first record contains labels.

- Keep a comma inside a quoted city name in the same field.
- Show the number of data records separately from the header.
- Flag rows that end before the last expected column.

## Output

Open orders.csv and select **First row contains names**.
Choose **Summarize** to inspect the quantity column.

![Result mockup](screenshots/rowmeter-preview-result1-be98cd.jpg)

In this example two of twenty orders have no quantity.
Check the original rows before replacing blanks with zeroes.
A missing entry may mean the order is still pending.

## Changelog

Read the [design history](CHANGELOG.md) for details of the report format.
The [checksum table](CHECKSUMS.md) covers the documentation files in this preview.

## License

See the [ISC license](LICENSE) for redistribution terms.
