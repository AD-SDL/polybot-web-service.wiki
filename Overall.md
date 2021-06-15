# Overall Architecture of PolyBot Web Service

The PolyBot web service is built as a two separate services:

- *Web Service* that receives requests from other services
- *AI Planner* that sends requests to other services

![sketch](./img/task-triggering.svg)

## Web Service

The "Web Service" is a FastAPI server that provides a REST interface.

Key endpoints include:

- `/ingest`: Send a completed data record to be stored and used to inform new experiments.
  Stores the data to disk in a JSON format, and sends events to a Redis queue.

**TODO**: Provide a Token-based security wrapper interfaces.

## AI Planner

The AI Planner is a [Colmena process](http://colmena.rtfd.org/) that responds to events in the web service
and plans new experiments.

At present, the planning algorithm is simple: send a new task to the robot scheduler when a result is received by `/ingest`.  