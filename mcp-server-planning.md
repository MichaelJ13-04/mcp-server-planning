
# Planning an MCP Server for a RESTful Application

## 1. Project Overview

This project proposes an MCP (Model Context Protocol) server that connects an AI assistant to the National Highway Traffic Safety Administration (NHTSA) Vehicle Product Information Catalog (vPIC) REST API.

The purpose of the MCP server is to allow an AI assistant to retrieve, search, and summarize vehicle-related variable information through clearly defined tools and resources.

The project builds upon Module 4 Assignment 3, which used the NHTSA vPIC API with a GET request and filtered the returned data using the GroupName field to identify variables belonging to the "Active Safety System" group.

## 2. REST API Selection

**Selected API:** NHTSA Vehicle Product Information Catalog (vPIC)

**API website:** https://vpic.nhtsa.dot.gov/api/

**API endpoint:**

https://vpic.nhtsa.dot.gov/api/vehicles/GetVehicleVariableList?format=json

**HTTP method:** GET

**Response format:** JSON

The NHTSA vPIC API provides vehicle-related information, including variable names, descriptions, data types, and groups.

The API does not require an API key for this endpoint. The MCP server will retrieve the information and make it easier for an AI assistant to access.

## 3. MCP Server Objectives

The MCP server will provide a structured connection between an AI assistant and the NHTSA REST API.

The main objectives are:

- Retrieve vehicle variables from the NHTSA API.
- Filter variables by their group name.
- Search for individual vehicle variables.
- Return useful information in a structured format.
- Summarize the number of matching results.
- Handle API errors and invalid requests.
- Provide the AI assistant with reliable access to vehicle information.

## 4. MCP Tools

The server will expose the following tools:

### Tool 1: get_active_safety_variables

**Purpose:** Retrieve all vehicle variables associated with the Active Safety System group.

**Input:** No required input.

**Process:**
1. Send a GET request to the NHTSA API.
2. Retrieve the JSON response.
3. Read the Results array.
4. Filter results where GroupName equals "Active Safety System".
5. Return the matching variables and the total number of results.

**Output:** A structured list of matching variables, including their IDs, names, descriptions, and data types.

### Tool 2: search_vehicle_variables

**Purpose:** Search for vehicle variables using a name or keyword.

**Input:** A search term supplied by the user.

**Process:**
1. Validate the search term.
2. Retrieve the vehicle variable list.
3. Search the variable names and descriptions.
4. Return matching results.

**Output:** A list of matching vehicle variables.

### Tool 3: get_vehicle_variable_details

**Purpose:** Retrieve information about a specific vehicle variable.

**Input:** A vehicle variable ID.

**Process:**
1. Validate the supplied ID.
2. Retrieve the vehicle variable list.
3. Find the variable with the matching ID.
4. Return its name, description, group, and data type.

**Output:** Details for the requested vehicle variable or a message explaining that no matching variable was found.

## 5. MCP Resources

The server will provide resources that allow an AI assistant to access vehicle information in a consistent format.

**Resource 1:** `vpic://variables`

Provides the complete list of vehicle variables returned by the NHTSA API.

**Resource 2:** `vpic://variables/active-safety`

Provides vehicle variables filtered to the Active Safety System group.

These resources will make the API information available to the AI assistant without requiring the user to manually access the REST API.

## 6. MCP Prompts

The server will include a reusable prompt called:

**summarize_active_safety_variables**

Purpose: Instruct the AI assistant to summarize the vehicle variables associated with the Active Safety System group.

The prompt will request:
- A brief explanation of each matching variable.
- The variable's name and ID.
- Its data type.
- Its description.
- The total number of matching variables.

This will help users understand the returned API information without having to interpret the raw JSON response themselves.

## 7. Data Flow and Architecture

The planned system will follow this process:

1. The user asks the AI assistant a question about vehicle variables.
2. The AI assistant identifies the appropriate MCP tool or resource.
3. The MCP server receives the request.
4. The server validates the request and its parameters.
5. The server sends an HTTP GET request to the NHTSA vPIC REST API.
6. The NHTSA API returns JSON data.
7. The MCP server processes and filters the response.
8. The MCP server returns structured results to the AI assistant.
9. The AI assistant summarizes the information for the user.

The MCP server will act as the connection between the AI assistant and the existing REST API. It will not replace the NHTSA API.

## 8. Technology Stack

The planned implementation will use:

- **Python:** Main programming language.
- **MCP Python SDK:** Creates the MCP server and exposes tools, resources, and prompts.
- **HTTPX or Requests:** Sends HTTP GET requests to the NHTSA API.
- **JSON:** Handles API responses and structured data.
- **GitHub:** Stores the project documentation and source code.
- **Visual Studio Code:** Development environment.

The server will use the MCP protocol to communicate with compatible AI applications.

## 9. Validation and Error Handling

The MCP server will validate all incoming tool parameters before making requests.

Examples of validation include:

- Search terms must not be empty.
- Variable IDs must be valid integers.
- Unsupported input types must be rejected.
- API responses must contain the expected JSON structure.

The server will also handle common errors, including:

- Network connection failures.
- API request timeouts.
- Unsuccessful HTTP status codes.
- Invalid JSON responses.
- Missing or empty search results.

When an error occurs, the server should return a clear message instead of crashing.

## 10. Security and Reliability

The MCP server will follow basic security and reliability practices.

- Only the required NHTSA API endpoint will be accessed.
- User input will be validated before processing.
- API requests will use reasonable timeout settings.
- The server will avoid exposing unnecessary system information.
- Responses will be checked before being returned.
- The implementation will respect the API's usage limits.

The server will be designed to process requests independently and avoid storing unnecessary user information.

## 11. Implementation Plan

The project will be completed in the following stages:

**Stage 1: Review the REST API**

Review the existing NHTSA API endpoint, response format, and Active Safety System filtering logic from Module 4 Assignment 3.

**Stage 2: Set Up the MCP Server**

Create a Python project and install the required MCP SDK and HTTP client libraries.

**Stage 3: Create MCP Tools**

Implement the tools for retrieving, searching, and looking up vehicle variables.

**Stage 4: Create MCP Resources and Prompts**

Expose the vehicle variable data through MCP resources and create a reusable summary prompt.

**Stage 5: Add Validation and Error Handling**

Validate incoming requests and handle API failures.

**Stage 6: Test the MCP Server**

Test each tool with valid and invalid inputs. Confirm that the Active Safety System filter returns the expected results.

**Stage 7: Document and Publish**

Store the project documentation and implementation files in a public GitHub repository.

## 12. Testing Strategy

The MCP server will be tested to verify that it communicates correctly with the NHTSA API.

Testing will include:

- Confirming that the API returns a successful response.
- Confirming that the Active Safety System filter works correctly.
- Searching for an existing vehicle variable.
- Searching for a keyword with no matching results.
- Looking up a valid variable ID.
- Testing an invalid variable ID.
- Testing network and API error handling.
- Confirming that results are returned in a structured format.

Successful testing will demonstrate that the MCP server can retrieve and organize information from the REST API.

## 13. Expected Outcome

The expected result is a functional plan for an MCP server that connects an AI assistant to the NHTSA vPIC REST API.

The server will allow users to retrieve vehicle variables, search vehicle information, and receive understandable summaries through MCP tools, resources, and prompts.

This project demonstrates how an existing RESTful API can be extended with the Model Context Protocol to make its information more accessible to AI applications.

## 14. References

National Highway Traffic Safety Administration. (n.d.). Vehicle Product Information Catalog (vPIC). https://vpic.nhtsa.dot.gov/api/

Model Context Protocol. (n.d.). Official documentation. https://modelcontextprotocol.io/

