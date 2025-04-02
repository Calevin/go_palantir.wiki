### Build
```
go build -o palantir main.go 
```

### Run
```
./palantir -path=./files_project -out=output.csv
```

### Project
```
/project
├── cmd
│   └── main.go        // Orquestación general, parsea flags y coordina los parsers y exportadores.
├── parser
│   ├── controller.go  // Funciones para parsear Controllers.
│   └── service.go     // Funciones para parsear Services.
└── storage
    ├── controllerToSqlite.go      // Implementación para almacenar en SQLite.
    ├── controllerToCsv.go         // Exportación a CSV.
    └── controllerToHtml.go        // Exportación a HTML.
```