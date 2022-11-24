Solo es visible los campos publicos no los privados
@ViewChild with ng if
https://stackoverflow.com/questions/39366981/viewchild-in-ngif
```
@ViewChild("tablefirmantes", { static: false })
  set content(element) {
    if (element) {
      this.tablefirmantes = element
      this.getDataFirmante()
    }
  }
```
