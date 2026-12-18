# CLI Usage

Run commands from the project root using `./sis`:

## Add a Student
```bash
./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
```

## List Students
```bash
./sis list
```

## Update a Student
Update one or more fields by student ID:
```bash
./sis update --id 1001 --email ali.yilmaz@school.edu --dept EEE
```

## Delete a Student
```bash
./sis delete --id 1001
```

## Help
```bash
./sis --help
```
