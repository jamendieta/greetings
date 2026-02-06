#Saludo Module en GO

##Instalacion
Ejecuta el siguiente comando para instalar el paquete:
```bash
go get -u github.com/jamendieta/greetings
```

```go
package main

import (
	"fmt"

	"github.com/jamendieta/greetings"
)

func main() {

	message, err := greetings.Hello("Jimmy")

	if err != nil {
		fmt.Println("error: ", err)
		return
	}
	fmt.Println(message)
}

```
