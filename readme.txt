Hello World
This is my first update

SAP CPI Exception Subprocess Design (No Email Alert)
Capturing XML Payload & Backend Error Responses for Debugging
Version: 1.0
Objective: Capture all failure details (outgoing XML payload + backend error response) when an external API call fails, without sending email alerts. Debugging is done entirely via CPI's Message Processing Log (MPL) and Data Store.

1. High-Level Integration Flow
text
Main Integration Flow (Happy Path)
    │
    ├── Step 1: Prepare request (Content Modifier)
    ├── Step 2: Call external API (HTTP Receiver Adapter)   ←── IF FAILS, triggers Exception Subprocess
    │
    └── [Exception Subprocess] ←── Starts with Error Start event
            │
            ├── Content Modifier (Capture error details as properties)
            ├── Groovy Script (Format error report + Attach to MPL)
            ├── Data Store Write (Persist failed message for audit/replay)
            └── Error End / Message End event (NO EMAIL SENT)
2. The XML Payload Example (The Data We Send)
Assume we are sending a Sales Order to an external ERP API (https://api.erp-system.com/v1/orders).
The <Currency> field is missing, which will cause a backend validation error.

xml
<Order>
    <Header>
        <OrderID>PO-12345</OrderID>
        <CustomerID>CUST-001</CustomerID>
        <Date>2026-07-27</Date>
        <!-- Mandatory field 'Currency' is MISSING here! -->
    </Header>
    <Items>
        <Item>
            <ProductID>P-100</ProductID>
            <Quantity>5</Quantity>
            <Price>99.99</Price>
        </Item>
    </Items>
</Order>
3. The Simulated Failure (What Goes Wrong)
The external ERP rejects the request because the Currency is missing. It returns:

HTTP Status: 400 Bad Request

Backend Error Response (JSON):

json
{
  "errorCode": "MISSING_FIELD",
  "field": "Currency",
  "message": "Currency is mandatory for order processing"
}
The CPI HTTP adapter throws an HttpOperationFailedException, which immediately triggers the Exception Subprocess.

4. Step-by-Step Configuration (No Email)
Step 4.1: Content Modifier (Capture Error Info)
Inside the Exception Subprocess, add a Content Modifier to store error details as Exchange Properties.

Type	Name	Value / Expression
Exchange Property	errorMessage	${exception.message}
Exchange Property	errorStackTrace	${exception.stacktrace}
Exchange Property	errorTimestamp	${date:now:yyyy-MM-dd HH:mm:ss}
Exchange Property	failedEndpoint	${header.CamelHttpUri}
Step 4.2: Groovy Script (Format & Attach to MPL)
Add a Groovy Script step. This script does the following:

Extracts the backend's specific error response body (e.g., the JSON error above).

Builds a unified text error report.

Attaches the report, the outgoing XML, and the backend error to the MPL as downloadable files.

Note: No email logic is present.

groovy
import com.sap.gateway.ip.core.customdev.util.Message
import org.apache.camel.http.common.HttpOperationFailedException

def Message processData(Message message) {
    def properties = message.getProperties()
    
    // 1. Basic error details from Content Modifier
    def errorMsg = properties.get("errorMessage") ?: "Unknown error"
    def errorStack = properties.get("errorStackTrace") ?: "No stack trace"
    def timestamp = properties.get("errorTimestamp") ?: new Date().format("yyyy-MM-dd HH:mm:ss")
    def endpoint = properties.get("failedEndpoint") ?: "Unknown endpoint"
    
    // 2. The original XML payload we tried to send
    def originalPayload = message.getBody(String)
    
    // 3. Extract the backend's detailed error response (Crucial for debugging)
    def backendErrorResponse = "Not available"
    def caughtException = properties.get("CamelExceptionCaught")
    if (caughtException instanceof HttpOperationFailedException) {
        backendErrorResponse = caughtException.getResponseBody() 
        if (backendErrorResponse == null) backendErrorResponse = "No response body"
    }
    
    // 4. Build the final debug report
    def errorReport = """
    ============================================
    ERROR REPORT - Integration Failure
    ============================================
    Timestamp       : ${timestamp}
    Failed Endpoint : ${endpoint}
    HTTP Status     : ${caughtException instanceof HttpOperationFailedException ? caughtException.getStatusCode() : 'N/A'}
    --------------------------------------------
    BACKEND ERROR RESPONSE (Root Cause):
    ${backendErrorResponse}
    --------------------------------------------
    TECHNICAL EXCEPTION:
    ${errorMsg}
    --------------------------------------------
    STACK TRACE:
    ${errorStack}
    --------------------------------------------
    OUTGOING XML PAYLOAD (what we sent):
    ${originalPayload}
    ============================================
    """
    
    // 5. Set this report as the message body (for Data Store)
    message.setBody(errorReport)
    
    // 6. Attach EVERYTHING to the MPL for debugging via CPI Monitor
    def messageLog = messageLogFactory.getMessageLog(message)
    if (messageLog != null) {
        messageLog.addAttachmentAsString("Error_Report", errorReport, "text/plain")
        messageLog.addAttachmentAsString("Outgoing_XML", originalPayload, "application/xml")
        messageLog.addAttachmentAsString("Backend_Error_Response", backendErrorResponse, "application/json")
    }
    
    return message
}
Step 4.3: Data Store Write (Persist for Reprocessing)
Add a Data Store Write step to save the failed message permanently.

Field	Configuration
Name	FailedMessagesStore
Key	${property.errorTimestamp}-${uuid} (Ensures uniqueness)
Value	${body} (Contains the full error report)
Retention	7 Days (Adjust as needed for audit)
Step 4.4: End Event
Finish the Exception Subprocess with either:

Error End: Marks the message as "Failed" in the CPI dashboard.

Message End: Marks it as "Completed" (if you want to return a custom error response to the sender).

5. How to Debug Without Email
Since emails are removed, use these two CPI-native tools to view the captured details:

Source	What is stored	How to access
Message Processing Log (MPL)	The full error report, the original XML, and the backend error response as attachments.	Go to Monitor → Message Processing. Open the failed message. Click the Attachments tab to download the Error_Report, Outgoing_XML, and Backend_Error_Response files.
Data Store	The complete text of the error report persisted as an entry.	Go to Monitor → Data Store. Open FailedMessagesStore and search by the timestamp key to view the entry.
6. How the Debug Report Helps You
When you download the Error_Report attachment from the MPL, you will see this:

text
============================================
ERROR REPORT - Integration Failure
============================================
Timestamp       : 2026-07-27 14:30:45
Failed Endpoint : https://api.erp-system.com/v1/orders
HTTP Status     : 400
--------------------------------------------
BACKEND ERROR RESPONSE (Root Cause):
{"errorCode":"MISSING_FIELD","field":"Currency","message":"Currency is mandatory for order processing"}
--------------------------------------------
TECHNICAL EXCEPTION:
HTTP operation failed invoking https://api.erp-system.com/v1/orders with statusCode: 400
--------------------------------------------
OUTGOING XML PAYLOAD (what we sent):
<Order>
    <Header>
        <OrderID>PO-12345</OrderID>
        <CustomerID>CUST-001</CustomerID>
        <Date>2026-07-27</Date>
    </Header>
    <Items>
        <Item>
            <ProductID>P-100</ProductID>
            <Quantity>5</Quantity>
            <Price>99.99</Price>
        </Item>
    </Items>
</Order>
============================================
Debugging Insight:
By looking at the BACKEND ERROR RESPONSE, you immediately know the API wants a Currency field. By looking at the OUTGOING XML PAYLOAD, you see the <Currency> tag is missing. The fix is to add <Currency>USD</Currency> in your Content Modifier or Mapping step.

7. Summary of Best Practices
Never fail silently: Always implement an Exception Subprocess for HTTP calls.

Capture the downstream response: Always extract HttpOperationFailedException.getResponseBody() – this tells you exactly why the backend rejected the call, saving hours of guessing.

Use MPL Attachments: Storing the payloads as attachments keeps the main MPL view clean while giving developers one-click access to raw data.

Persist for Replay: Use Data Store to keep failed messages so they can be reprocessed after the issue is fixed.

--- End of Document ---
