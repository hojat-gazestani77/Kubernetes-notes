# Inbound port (interface)

In Hexagonal Architecture the inbound port (interface) purpose is to define **what your application can do**, without defining how that operation is implemented.


1. What is `IngestAlerts`

`application/ports/inbound/ingest_alerts.py`

```python
from abc import ABC, abstractmethod

from models.alert import Alert

class IngestAlerts(ABC):
  @abstractmethod
  async def execute(self, alerts: list[Alert]) -> None:
    pass
```

> Any class that wants to provide the functionality of ingesting alerts must implement an asynchronous `execute()` method that accepts a list of `Alert` object.


> There no business logic here. It's just a contract.

2. Why do we need it?

Imagine your application receives alerts from different sources:

- Zabbix
- Alertmanager
- Solarwinds

All these sources might need to ingest alerts.

Without an interface, your FastAPI router might directly depend on a spedific implementation.

```python
@router.post("/alerts")
async def ingest_alerts(alerts: list[Alert]):
  service = IngestAlertsService()
  await service.execute(alerts)
```

This create a direct dependency on the implementation.

instead, Hexagonal Architecture seperates the contract from the implementation.


```
Inbound adapters
Alertmanager, Zabbix, Solarwinds
-> 
Use the port contract
->
IngestAlerts
Inbound port / interface
->
Application service
Implements the business operation
->
Outbound ports and adapters
Database, Message Queue, External APIs.
```

3. where do we implement `IngestAlerts`?

`application/services/ingest_alerts_service.py`

```python
from application.ports.inbound.ingest_alerts import IngestAlerts
from models.alert import Alert

class IngestAlertsService(IngestAlerts):

  async def execute(self, alerts: list[Alert]) -> None:
    for alert in alerts:
      # Business logic
      print(f"Proccessing alert: {alert}")
```

means `IngestAlertsService` promises to implement the contract defined by `IngestAlerts`.

Python will enforce the abstract method requirement when you try to instrantiate the class.

4. Why pass `IngestAlerts` to the FastAPI router?

Here dependency inversion becomes important.

Instead of making your router instantiate a particular service, inject the dependency.

e.g:

`adapters/inbound/alerts_router.py`

```python
from fastapi import APIRouter, Depends

from application.ports.inbound.ingest_alerts import IngestAlerts

router = APIRouter()

@router.post("/alerts")
async def ingest_alerts(
  alerts: list[Alerts],
  service: IngestAlerts = Depends(get_ingest_alerts_service),
):
  await service.execute(alerts)
  return {"message": "Alerts ingestd"}
```

The dependency provider:

```python
def get_ingest_alerts_service() -> IngestAlerts:
  return IngestAlertsService()
```

**The router knows about `IngestAlerts`, but it doesn't need to know about` IngestAlertsService`.**

You can replace the implementation without changing the router.



## **5. Why is this useful in real projects?**

Imagine tomorrow you want to replace your implementation.

|Component|Current|Future|
|---|---|---|
|Inbound port|IngestAlerts|IngestAlerts|
|Implementation|IngestAlertsService|IngestAlertsV2Service|
|Router|FastAPI|FastAPI|

The router doesn't need to change.

You only change the dependency injection configuration.

This also makes unit testing easier because you can inject a mock implementation.

## **6. One important distinction**

Don't confuse these three concepts:

|Concept|Responsibility|
|---|---|
|Inbound port|Defines what the application can do|
|Inbound adapter|Receives external requests and calls the port|
|Application service|Implements the application use case|

For your project:

- `IngestAlerts` → Port
- `alerts_router.py` → Inbound adapter
- `IngestAlertsService` → Application service

**The key principle to remember:**

The router depends on an abstraction, not a concrete implementation.

---


**1. target architecture**

![[Screenshot 1405-09-23 at 12.56.59 PM.png]]

