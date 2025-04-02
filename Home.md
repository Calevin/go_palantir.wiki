### Build
```
go build -o bin/palantir ./cmd/main.go                                                                                                                                                                                  
```

### Run
```
./palantir -path=../files_project -out_csv=output.csv
./palantir -path=../files_project -out_sqlite=output.db
./palantir -path=../files_project -out_web=test
```

### Project
```
/project
├── bin
│   └── palantir       // Binario
├── cmd
│   └── main.go        // Orquestación general, parsea flags y coordina los parsers y exportadores.
├── files_project      // Archivos a procesar
├── go.mod
├── go.sum
├── parser
│   ├── controller.go  // Funciones para parsear Controllers.
│   └── service.go     // Funciones para parsear Services.
└── storage
    ├── controllerToSqlite.go      // Implementación para almacenar en SQLite.
    ├── controllerToCsv.go         // Exportación a CSV.
    └── controllerToWeb.go         // Exportación a web.
```