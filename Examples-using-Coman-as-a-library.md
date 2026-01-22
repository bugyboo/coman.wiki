## Usage as Library

Coman can be used as a library for programmatic API collection management and HTTP requests:

JSON file for apis collections : 

_my-apis.json_
```json
[
  {
    "name": "my-api",
    "url": "http://localhost:8080",
    "headers": [],
    "requests": [
      {
        "name": "get-users",
        "endpoint": "/users",
        "method": "Get",
        "headers": [
          [
            "Authorization",
            "Bearer token"
          ]
        ],
        "body": null
      }
    ]
  }
]
```

# Example 1
_coman run my-api get-users_
```rust
use std::time::Duration;

use coman::{CollectionManager, HttpClient};
use serde::{Deserialize};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {

    let manager = CollectionManager::new(Some("my-apis.json".to_string()));

    let client = HttpClient::new()
        .with_follow_redirects(false)
        .with_timeout(Duration::from_secs(90));

    // Or execute a saved endpoint directly
    let response = client.execute_endpoint(&manager, "my-api", "get-users").await?;
    println!("Response: {}", response.body);
}

```

# Example 2
_coman req get 'http://localhost:8080/users'_
```rust
use std::time::Duration;

use coman::{CollectionManager, HttpClient};
use serde::{Deserialize};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {

    let client = HttpClient::new();
    let response = client
        .get("http://localhost:8080/users")
        .headers(vec![("Authorization".to_string(), "Bearer token".to_string())])
        .body("user=test")
        .send()
        .await?;

    println!("Response: {}", response.body);
}

```

# Example 3
_coman man col api-local 'http://localhost:3000'_

_coman man endpoint api-local users '/users' -H 'content-type: application/json'_
```rust
use std::time::Duration;

use coman::{CollectionManager, HttpClient};
use serde::{Deserialize};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {

    // Create a collection manager with a custom file path
    let manager = CollectionManager::default();

    // Add a new collection
    manager.add_collection("api-local", "http://localhost:3000", vec![("content-type".to_owned(), "application/json".to_owned())])?;

    // Add an endpoint to the collection
    manager.add_endpoint(
        "api-local",
        "get-users",
        "/users",
        Method::Get,
        vec![("Authorization".to_string(), "Bearer token".to_string())],
        None,
    )?;

    let response = HttpClient::new()
        .execute_endpoint(&manager, "api-local", "get-users")
        .await?;

    println!("Response: {}", response.body);
}

```
