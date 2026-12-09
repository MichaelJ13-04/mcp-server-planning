
# Planning an MCP Server for a RESTful Application

## 1. Project Overview

This project plans a Model Context Protocol (MCP) server that gives an AI assistant a structured way to work with vehicle-variable information. The design builds on the National Highway Traffic Safety Administration (NHTSA) Vehicle Product Information Catalog (vPIC) API used in Module 4, Assignment 3.

The original exercise retrieved the vPIC vehicle-variable list with an HTTP GET request and filtered the JSON `Results` array for records whose `GroupName` was `Active Safety System`. This project extends that work by planning an internal RESTful application with all four CRUD operations (GET, POST, PUT, and DELETE), then connecting that application to an MCP server.

The NHTSA vPIC endpoint is the upstream public data source. It is a read-only source for this design. The planned internal REST application will expose the CRUD interface and store user-selected/saved vehicle-variable records. POST, PUT, and DELETE will change records in the internal application; they will not attempt to modify NHTSA data.

## 2. Underlying API Selection

### Public API

- **Name:** NHTSA Vehicle Product Information Catalog (vPIC)
- **Documentation:** https://vpic.nhtsa.dot.gov/api/
- **Endpoint used:** `https://vpic.nhtsa.dot.gov/api/vehicles/GetVehicleVariableList?format=json`
- **HTTP method:** GET
- **Response format:** JSON

The vPIC API provides vehicle-related data, including variable IDs, names, descriptions, data types, and group names. It is appropriate for an AI interface because the information is structured, has identifiable fields, and can be filtered or searched to answer questions about vehicle variables.

### Resource identification and statelessness

The planned REST service identifies each saved vehicle-variable record by a unique ID in its URI. For example, `/api/saved-vehicle-variables/12` identifies saved record 12. The collection URI `/api/saved-vehicle-variables` identifies the collection.

The REST service will be stateless. Each request must contain the information needed to process that request, such as the record ID, query parameters, or JSON request body. The server will not depend on conversational history or a previous HTTP request to understand the current request. Persistent saved records will be stored in a database; storing application data does not make the HTTP interaction stateful.

## 3. Planned RESTful API Extension: CRUD Design

The internal REST application will consume the NHTSA vPIC endpoint to obtain source data and will provide a local collection for saving selected vehicle-variable records.

| HTTP method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/vehicle-variables` | Retrieve the current vehicle-variable list from vPIC; optionally filter by `group` or `search`. |
| GET | `/api/saved-vehicle-variables` | Retrieve all saved vehicle-variable records from the local database. |
| GET | `/api/saved-vehicle-variables/{id}` | Retrieve one saved record by its unique ID. |
| POST | `/api/saved-vehicle-variables` | Create a saved record in the local database. |
| PUT | `/api/saved-vehicle-variables/{id}` | Replace/update an existing saved record. |
| DELETE | `/api/saved-vehicle-variables/{id}` | Delete a saved record. |

### Request and response examples

**GET `/api/vehicle-variables?group=Active%20Safety%20System`**

The service makes a GET request to the vPIC endpoint, reads the JSON `Results` array, and returns only records matching the requested group. A successful response is JSON containing the matching records and a result count.

**POST `/api/saved-vehicle-variables`**

Example request body:

```json
{
  "variable_id": 123,
  "name": "Example Vehicle Variable",
  "group_name": "Active Safety System",
  "data_type": "string",
  "description": "Example description"
}
```

The service validates the required fields, creates a database record, and returns the new record with its generated ID. The example values are illustrative; a real request will use a variable returned by vPIC.

**PUT `/api/saved-vehicle-variables/12`**

Example request body:

```json
{
  "variable_id": 123,
  "name": "Updated Vehicle Variable",
  "group_name": "Active Safety System",
  "data_type": "string",
  "description": "Updated description"
}
```

The service checks whether saved record 12 exists, validates the replacement data, updates it, and returns the updated record.

**DELETE `/api/saved-vehicle-variables/12`**

The service checks whether record 12 exists, deletes it, and returns a success status/message. If it does not exist, the service returns a not-found response.

### Status codes

- `200 OK`: successful GET, PUT, or DELETE operation.
- `201 Created`: a saved record was created successfully.
- `400 Bad Request`: missing or invalid request data.
- `404 Not Found`: the requested saved record does not exist.
- `502 Bad Gateway`: the upstream vPIC service returned an unusable response.
- `503 Service Unavailable`: the upstream service cannot be reached.
- `500 Internal Server Error`: an unexpected internal error occurred.

## 4. MCP Capability Mapping

The MCP server will expose capabilities rather than asking the model to construct HTTP requests directly. The planned implementation will use FastMCP decorators for tools, resources, and prompts.

### Tools (`@mcp.tool`)

Tools are callable functions. They perform retrieval or state-changing operations after validating their input.

| Tool | Parameters / input schema | Purpose and return type |
|---|---|---|
| `get_vehicle_variables` | Optional `group: str`, optional `search: str` | Calls the internal GET endpoint and returns a JSON-compatible object containing matching vehicle variables and a count. |
| `get_saved_vehicle_variable` | `record_id: int` | Calls the internal GET-by-ID endpoint and returns one saved record as a JSON-compatible object. |
| `create_saved_vehicle_variable` | `variable_id: int`, `name: str`, `group_name: str`, `data_type: str`, `description: str` | Calls POST and returns the created record. |
| `update_saved_vehicle_variable` | `record_id: int` plus the record fields listed above | Calls PUT and returns the updated record. |
| `delete_saved_vehicle_variable` | `record_id: int` | Calls DELETE and returns a confirmation message/object. |

### Resources (`@mcp.resource`)

Resources are read-only information sources that the client can discover and read. They will map to GET operations on the internal REST API.

- `vpic://vehicle-variables` — reads the current vehicle-variable collection from `GET /api/vehicle-variables`.
- `vpic://vehicle-variables/active-safety` — reads the Active Safety System subset from the same GET endpoint with the group filter.
- `vpic://saved-vehicle-variables` — reads saved records from `GET /api/saved-vehicle-variables`.

The URI scheme and path identify the type of information requested. These stable, descriptive URIs allow the MCP client to discover and request specific data. Resources will not create, update, or delete records.

### Prompts (`@mcp.prompt`)

Prompts are reusable templates that help the model gather and organize the information needed before it calls a tool. A prompt does not perform the REST operation itself.

- `search_vehicle_variables` — asks what keyword or group the user wants to search and guides the model to call `get_vehicle_variables`.
- `save_vehicle_variable` — asks for or confirms the variable ID and record details, then guides the model to call `create_saved_vehicle_variable`.
- `update_saved_vehicle_variable` — asks for the saved record ID and the replacement values, then guides the model to call `update_saved_vehicle_variable`.
- `remove_saved_vehicle_variable` — asks the user to confirm the record ID before guiding the model to call `delete_saved_vehicle_variable`.

This separation keeps prompt definitions focused on conversation and parameter gathering, while tools are responsible for actual retrieval and state changes.

## 5. Interaction Data Flow

The system will use the MCP Host, MCP Client, MCP Server, internal REST application, and upstream NHTSA vPIC API.

1. The user asks the AI assistant to find, save, update, or delete vehicle-variable information.
2. The MCP Host (the AI application) uses its MCP Client to discover the server's available tools, resources, and prompts.
3. The MCP Client sends an MCP request to the MCP Server using JSON-RPC.
4. The MCP Server checks the requested capability and validates the input against its declared schema.
5. For a read request, the relevant tool or resource makes an asynchronous HTTP request to the internal REST application. The internal application obtains source vehicle-variable data from vPIC when needed.
6. For a create, update, or delete request, the MCP tool makes the corresponding POST, PUT, or DELETE request to the internal REST application.
7. The internal REST application validates the request and reads or changes the local database as appropriate.
8. The REST application returns a JSON response and HTTP status code. The MCP server converts successful data into a structured MCP result.
9. The MCP server returns the result to the MCP Client, and the Host presents the information to the user.

### JSON-RPC and transport

MCP uses JSON-RPC messages for communication between the client and server. This design will use the **STDIO transport** for a locally launched Python MCP server. The MCP Host launches the server process and communicates with it through standard input and standard output. Diagnostic logging will go to standard error so it does not interfere with protocol messages.

The STDIO transport is selected because this is a planned local development project. If the server is later hosted for multiple remote clients, Streamable HTTP can be considered as a deployment alternative.

### Asynchronous REST calls

The MCP tool functions will use `httpx.AsyncClient` to call the internal REST service without blocking the event loop while waiting for network responses. The internal REST application will use an asynchronous HTTP client such as HTTPX to retrieve the upstream vPIC JSON data.

### Stateless execution

Every tool execution will be independent. Required values, such as a record ID or record fields, will be supplied in that tool call. The server will not assume that a previous tool call established hidden conversational state. The database will preserve saved records between requests, while each HTTP request remains independently processable.

### Input validation and JSON-RPC flow

The MCP SDK will validate tool arguments against the declared input schema. The tool will then perform additional checks before making the REST call, such as ensuring IDs are positive integers and required text fields are not blank. Invalid input will produce a clear error result that tells the model what needs to be corrected. The downstream REST application will validate the request again because it is responsible for protecting its own data.

## 6. Decorator Implementation Details

The following Python example illustrates the planned FastMCP structure. It is a design example, not a claim that the server has already been implemented or deployed.

```python
import httpx
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Vehicle Variable MCP Server")
API_BASE = "http://127.0.0.1:5000/api"

@mcp.tool()
async def get_vehicle_variables(
    group: str = "",
    search: str = ""
) -> dict:
    """Retrieve vehicle variables, optionally filtered by group or search term."""
    params = {}
    if group.strip():
        params["group"] = group.strip()
    if search.strip():
        params["search"] = search.strip()

    async with httpx.AsyncClient(timeout=15.0) as client:
        response = await client.get(
            f"{API_BASE}/vehicle-variables",
            params=params
        )
        response.raise_for_status()
        return response.json()

@mcp.tool()
async def create_saved_vehicle_variable(
    variable_id: int,
    name: str,
    group_name: str,
    data_type: str,
    description: str
) -> dict:
    """Save a vehicle variable in the application's local database."""
    if variable_id <= 0:
        raise ValueError("variable_id must be a positive integer.")
    if not name.strip() or not group_name.strip():
        raise ValueError("name and group_name are required.")

    payload = {
        "variable_id": variable_id,
        "name": name.strip(),
        "group_name": group_name.strip(),
        "data_type": data_type.strip(),
        "description": description.strip()
    }

    async with httpx.AsyncClient(timeout=15.0) as client:
        response = await client.post(
            f"{API_BASE}/saved-vehicle-variables",
            json=payload
        )
        response.raise_for_status()
        return response.json()

@mcp.resource("vpic://vehicle-variables/active-safety")
async def active_safety_variables() -> str:
    """Read vehicle variables in the Active Safety System group."""
    async with httpx.AsyncClient(timeout=15.0) as client:
        response = await client.get(
            f"{API_BASE}/vehicle-variables",
            params={"group": "Active Safety System"}
        )
        response.raise_for_status()
        return response.text

@mcp.prompt()
def search_vehicle_variables(keyword: str) -> str:
    """Prepare a focused search for vehicle variables."""
    return (
        f"Find vehicle variables related to '{keyword}'. "
        "Use the get_vehicle_variables tool and summarize matching names, "
        "IDs, groups, data types, and descriptions."
    )
```

The remaining update and delete tools will follow the same pattern: validate their parameters, call the matching internal REST endpoint using PUT or DELETE, check the HTTP response, and return the JSON result. Production code will also catch HTTPX exceptions and translate them into clear, non-sensitive tool errors.

## 7. Prompt Context, Parameter Extraction, and Error Handling

The prompts will guide the model to collect the information required for a tool call. For example, the save prompt will help identify the vehicle-variable ID and its name, group, data type, and description. If any required value is missing, the model should ask the user for that value instead of guessing.

The tool definitions will enforce validation independently of the prompts:

- IDs must be positive integers.
- Required names and group names must not be empty.
- Text values must have reasonable length limits.
- The update tool must receive a record ID and valid replacement fields.
- The delete tool must receive a valid record ID; the model should seek user confirmation before deletion.
- The server must check response status codes and expected JSON fields.

If the model sends malformed data, the MCP server will return a user-friendly error explaining the required format. For example: `record_id must be a positive integer.` The model can then ask the user to correct the value.

If the internal REST application returns a 404, the MCP tool will explain that the saved record was not found. If it returns a 400, the tool will report that the request data was invalid. If the upstream vPIC service fails or returns an unsuccessful response, the tool will report that vehicle data is temporarily unavailable. Unexpected server errors will be summarized without exposing stack traces, credentials, or internal configuration.

The prompts only organize the conversation and request the information needed. The tools perform GET retrieval and POST/PUT/DELETE state-changing operations. Resources remain read-only.

## 8. Technology Stack

- **Python:** Main programming language for the REST application and MCP server.
- **MCP Python SDK / FastMCP:** Defines the MCP server, tools, resources, and prompts.
- **Flask or FastAPI:** Runs the internal RESTful application. FastAPI is the planned choice for the implementation.
- **HTTPX:** Makes asynchronous HTTP requests to the vPIC API and internal REST endpoints.
- **SQLite:** Stores saved vehicle-variable records for the planned local application.
- **JSON:** Format for REST request and response bodies.
- **Visual Studio Code:** Development environment.
- **Git and GitHub:** Version control and project documentation.

## 9. Implementation Steps

1. **Project setup:** Create a Python project, configure a virtual environment, install the MCP Python SDK, FastAPI, Uvicorn, HTTPX, and database dependencies.
2. **Review the upstream API:** Confirm the vPIC endpoint, JSON response structure, and `GroupName` filtering used in the earlier assignment.
3. **Build the REST application:** Define the vehicle-variable and saved-record data structures and create the SQLite database.
4. **Implement REST CRUD routes:** Add GET collection and record routes, POST create, PUT update, and DELETE routes. Validate inputs and return appropriate HTTP status codes.
5. **Implement upstream data retrieval:** Use HTTPX to retrieve the vPIC data, check the response, parse JSON, and filter the `Results` list by group or search term.
6. **Create MCP tools:** Implement retrieval, create, update, and delete functions with FastMCP tool decorators and documented parameter schemas.
7. **Create MCP resources:** Define read-only resource URIs for all variables, Active Safety System variables, and saved records.
8. **Create MCP prompts:** Define reusable search, save, update, and delete prompts to guide parameter collection and safe tool selection.
9. **Add validation and error handling:** Validate arguments and REST payloads, handle network failures and HTTP errors, and return clear messages.
10. **Integration testing:** Test the REST routes and MCP server using an MCP test client and verify that the tools call the correct REST operations.
11. **Final review and documentation:** Review the server contract, document setup and usage, and commit the planning document and implementation files to GitHub.
12. **Deployment:** Run the REST application with Uvicorn and configure the MCP server for local STDIO launch. For a future remote deployment, evaluate Streamable HTTP, secure authentication, HTTPS, and managed hosting.

## 10. Testing Strategy

Testing will cover both the REST application and the MCP layer.

### REST API tests

- GET the vehicle-variable list and confirm a valid JSON response.
- Filter by `Active Safety System` and verify the returned records have the expected `GroupName`.
- GET the saved-record collection and a single saved record.
- POST a valid record and verify that it is stored and returned with an ID.
- PUT an existing record and verify that its values change.
- DELETE an existing record and verify that it is no longer returned.
- Test missing fields, invalid IDs, and requests for nonexistent records.
- Simulate an upstream timeout or unsuccessful vPIC response and verify that the application returns a useful error.

### MCP tests

- Confirm that the MCP client can discover the declared tools, resources, and prompts.
- Call each tool with valid arguments and verify the expected REST operation is used.
- Call tools with missing, malformed, or invalid parameters and confirm that clear errors are returned.
- Read each resource and confirm it returns read-only data from the correct REST endpoint.
- Verify that prompts guide the model to collect required parameters without performing state changes themselves.
- Verify that each tool call works independently and does not rely on previous conversational state.

## 11. Security, Reliability, and Deployment

The server will validate all user-supplied values and will not execute arbitrary URLs or commands supplied by the model. HTTP requests will use timeouts. Errors returned to the model will avoid exposing secrets or internal stack traces. The local database will be used only for saved records, and database changes will be performed through validated REST operations.

During development, the FastAPI application will run locally and the MCP server will use STDIO. The application will be tested before deployment. If remote access is later required, the REST service and MCP server will be hosted behind HTTPS with appropriate authentication, access controls, logging, and monitoring. The public vPIC endpoint will remain the upstream source for vehicle-variable information.

## 12. Expected Outcome

The expected outcome is a documented design for a RESTful application that consumes NHTSA vPIC data, supports all four CRUD operations for locally saved vehicle-variable records, and exposes its capabilities to an AI assistant through MCP tools, resources, and prompts.

The design demonstrates how a public REST API can be extended with a local CRUD service and connected to an AI client using MCP, JSON-RPC, and a defined transport.

## 13. References

National Highway Traffic Safety Administration. (n.d.). *Vehicle Product Information Catalog (vPIC).* https://vpic.nhtsa.dot.gov/api/

Model Context Protocol. (n.d.). *Model Context Protocol documentation.* https://modelcontextprotocol.io/

Model Context Protocol. (n.d.). *Python SDK documentation.* https://github.com/modelcontextprotocol/python-sdk
