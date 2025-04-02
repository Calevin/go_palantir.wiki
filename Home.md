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
    ├── sqlite.go      // Implementación para almacenar en SQLite.
    ├── csv.go         // Exportación a CSV.
    └── html.go        // Exportación a HTML.
```