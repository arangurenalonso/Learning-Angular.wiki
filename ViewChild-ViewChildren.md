Solo es visible los campos publicos no los privados
@ViewChild with ng if
```
@ViewChild("tablefirmantes", { static: false })
  set content(element) {
    if (element) {
      this.tablefirmantes = element
      this.getDataFirmante()
    }
  }
```