# Nessie Golang SDK

A modern Go SDK providing wrapper functions for the [Nessie API](http://api.nessieisreal.com/).

## Features

- Go modules support
- Idiomatic Go API wrappers for major Nessie resources
- Simple API key management

## Getting Started

1. **Clone the repository**

    ```sh
    git clone https://github.com/yourusername/nessie-golang-sdk.git
    cd nessie-golang-sdk
    ```

2. **Set your API Key**

    Edit `/lib/shared/shared.go` and set your API key:

    ```go
    var ApiKey = "{YOUR_API_KEY_HERE}"
    ```

3. **Get all customers**

    ```go
    import "nessie-golang-sdk/lib/customer"

    func main() {
        customers := customer.GetAllCustomers()
        fmt.Println(customers)
    }
    ```

    Example output:
    ```json
    [
      {
        "_id": "56241a12de4bf40b17111f9d",
        "address": {
          "street_number": "1112",
          "street_name": "Infinity Loop",
          "city": "Richmond",
          "state": "VA",
          "zip": "22211"
        },
        "first_name": "Anna",
        "last_name": "Kendrick"
      },
      ...
    ]
    ```

## License

MIT
