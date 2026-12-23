# Inventory and orders (course final project)

My course final project: three small .NET services and a web app that uses them. It keeps products, how many
of each are in which location, and orders.

## How it is split

| Service | What it does | Port |
|---|---|---|
| ProductService | products and categories | 5104 |
| InventoryService | stock by location, and every movement of it | 5105 |
| OrderService | orders and their status | 5106 |
| InventoryManagement.Web | the pages (ASP.NET Core MVC) | 5147 |

Each service has its own PostgreSQL database and the same four projects: API, Application, Domain and
Infrastructure. Commands and queries go through MediatR, and the APIs have two versions, v1 and v2.

## What happens when an order is made

1. OrderService asks ProductService for the name and the price of each product, and InventoryService whether there is
   enough of it.
2. It saves the order and asks InventoryService to reserve the stock.
3. It publishes `order.created` to RabbitMQ. The web app listens for the events of all three services, and open pages
   are updated over SignalR.

## Running it

```bash
docker compose up --build
```

It starts PostgreSQL, RabbitMQ, the three services and the web app. The pages are at `http://localhost:5147`, and each
service shows Swagger at `/swagger` on its own port. The passwords in the compose file are samples for a local machine.

The unit tests cover InventoryService:

```bash
dotnet test InventoryService.UnitTests
```

## A known limit

Saving the order and reserving its stock are two separate steps. If the second one fails, the order stays without a
reservation. An outbox table would close that gap.
