Solo es visible los campos publicos no los privados
@ViewChild with ng if
https://stackoverflow.com/questions/39366981/viewchild-in-ngif
```
  private selectCuentaBancaria: WidgetDropdownComponent<CompanyCuentaBancaria>;
  @ViewChild("cuentaBancaria", { static: false })
  set content(element: WidgetDropdownComponent<CompanyCuentaBancaria>) {
    if (element) {
      this.selectCuentaBancaria = element
      this.listCuentasBancarias()
    }
  }
```
```
@ViewChild("tablefirmantes", { static: false })
  set content(element) {
    if (element) {
      this.tablefirmantes = element
      this.getDataFirmante()
    }
  }
```
{ static: true } needs to be set when you want to access the ViewChild in ngOnInit.

{ static: false } can only be accessed in ngAfterViewInit. This is also what you want to go for when you have a structural directive (i.e. *ngIf) on your element in your template.