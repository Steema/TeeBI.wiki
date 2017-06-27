## Exporting data

In the same units that contain the import classes (BI.Data.xxx), there are exporting classes to perform the opposite, for example to generate a JSON file from the "Orders" TDataItem:

```pascal
uses BI.Data.JSON;
var JSON : TBIJSONExport;
JSON:= TBIJSON.ExportFormat;
JSON.Data := Orders;
WriteLn( JSON.AsString );
```

Data can be exported to the following formats: CSV, HTML, XML, JSON, Excel, ClientDataset, PDF.

[Export demo](https://github.com/Steema/BI/tree/master/demos/delphi/vcl/Export)

### Microsoft Excel exporting

Any TDataItem object can be exported to Microsoft Excel format (*.xls, *.xlsx, etc), without the need to have Excel installed on that machine, by using a "plugin" class to a 3rd party library.

The unit BI.Data.Excel.TMSFlexCel implements a small "plugin" to use TMS FlexCel library, available at:

<https://www.tmssoftware.com/site/flexcel.asp>

Other plugin classes should be easy to create as the quantity of code is minimal.

Example code:

```pascal
uses BI.Data.Excel, BI.Data.Excel.TMSFlexCel;
TBIExcelExport.Engine:=TBITMSFlexCel;
TBIExcelExport.SaveToFile(MyData, 'mydata.xlsx');
```

