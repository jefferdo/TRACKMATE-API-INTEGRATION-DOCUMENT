# AWCC Trackmate+ API Documentation

Version: **v1.1**  
Base URL: `https://awcc.online`

---

## Overview
Trackmate+ provides APIs to create shipments (AWB / Docket creation), generate labels, and manage shipment-related compliance data. All APIs use **Bearer Token authentication**.

This document consolidates and cleans the official documentation into a developer-friendly reference.

---

## Authentication

### Get Bearer Token
Generate a token before calling any protected API.

**Endpoint**  
`POST /docket_api/get_token`

**Headers**
```
Content-Type: application/json
```

**Request Body**
```json
{
  "company_id": "compnay_id",
  "email": "your_email@company.com",
  "password": "your_password"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "id": "100",
    "customer_id": "178",
    "email": "xyz@itdservices.in",
    "role": "customer",
    "token": "BASE64_TOKEN_VALUE"
  },
  "errors": []
}
```

**Usage**  
Include the token in all subsequent requests:
```
Authorization: Bearer BASE64_TOKEN_VALUE
```

---

## Create Shipment (Label API)

Creates a new shipment and generates an AWB/label.

**Endpoint**  
`POST /docket_api/create_docket`

**Headers**
```
Authorization: Bearer <TOKEN>
Content-Type: application/json
```

---

## Shipment Details

| Field | Type | Required | Description |
|-----|-----|---------|------------|
| tracking_no | string | Yes | Unique AWB / tracking number |
| reference_name | string | No | Reference name |
| customer_id | int | Yes | From auth response |
| origin_code | string | Yes | Country code or pincode |
| destination_code | string | Yes | Country code or pincode |
| product_code | string | Yes | Shipment product code |
| booking_date | string | Yes | YYYY-MM-DD |
| booking_time | string | Yes | HH:MM:SS |
| pcs | int | Yes | Total pieces |
| shipment_value | decimal | Yes | Total shipment value |
| shipment_value_currency | string | Yes | INR, USD, GBP |
| actual_weight | decimal | Yes | Weight in KG |
| shipment_invoice_no | string | Yes | Invoice number |
| shipment_invoice_date | string | Yes | YYYY-MM-DD |
| shipment_content | string | Yes | Shipment description |
| remark | string | No | Remarks |
| entry_type | int | Yes | Default: 2 |
| api_service_code | string | Yes | Courier service code |

---

## Free Form Invoice (NON-DOX)

Required when `new_docket_free_form_invoice = 1`

| Field | Type | Required | Description |
|-----|-----|---------|------------|
| new_docket_free_form_invoice | int | Conditional | 0 or 1 |
| free_form_invoice_type_id | int | Conditional | Invoice type |
| free_form_currency | string | Conditional | Currency |
| terms_of_trade | string | Conditional | FOB, CIF, DDP, etc |
| free_form_note_master_code | string | Conditional | SAMPLE, GIFT, SOLD |

---

## Docket Items

| Field | Type | Required | Description |
|-----|-----|---------|------------|
| actual_weight | decimal | Yes | Item weight (KG) |
| length | decimal | Yes | CM |
| width | decimal | Yes | CM |
| height | decimal | Yes | CM |
| number_of_boxes | int | Yes | Box count |

---

## Free Form Invoice Line Items

| Field | Type | Required | Description |
|-----|-----|---------|------------|
| total | decimal | Yes | rate × quantity |
| no_of_packages | int | Yes | Quantity |
| box_no | string | Yes | Box reference |
| rate | decimal | Yes | Unit rate |
| hscode | string | Yes | HS Code |
| description | string | Yes | Item description |
| unit_of_measurement | string | Yes | PCS, KG |
| unit_weight | decimal | Yes | KG |
| igst_amount | decimal | Yes | IGST amount |

---

## Shipper Details

All fields mandatory unless marked optional.

| Field | Description |
|-----|------------|
| shipper_name | Shipper name |
| shipper_company_name | Company |
| shipper_contact_no | Phone |
| shipper_email | Email |
| shipper_address_line_1 | Address |
| shipper_city | City |
| shipper_state | State |
| shipper_country | Country code |
| shipper_zip_code | Pincode |
| shipper_gstin_type | ID type |
| shipper_gstin_no | ID number |

---

## Consignee Details

Same structure as shipper. GST fields optional.

---

## Pickup Address (Optional)

Used when pickup is required.

| Field | Description |
|-----|------------|
| pickup_request | 1 = Yes, 2 = No |
| pickup_address_name | Name |
| pickup_address_contact_no | Phone |
| pickup_address_email | Email |
| pickup_address_city | City |

---

## KYC Details (Conditional)

Required when KYC is mandatory.

```json
"kyc_details": [
  {
    "document_type": "Aadhaar Number",
    "document_no": "123456789123",
    "document_sub_type": "doc_1",
    "file_path": "https://example.com/file.jpg"
  }
]
```

---

## Multiple Invoice Support

```json
"multiple_invoice": [
  {
    "mul_invoice_date": "2023-12-18",
    "mul_invoice_no": "INV234",
    "mul_order_no": "ORD234",
    "mul_currecny": "INR",
    "mul_invoice_amount": "50.00",
    "mul_eway_bill": "EW1234"
  }
]
```

---

## DHL-Specific Fields

| Field | Required | Description |
|-----|---------|------------|
| dhl_otp | Conditional | OTP for DHL |
| dhl_service | Conditional | DDP, DAP |

---

## Sample Request (Minimal)

```json
{
  "tracking_no": "TEST123",
  "customer_id": 178,
  "origin_code": "IN",
  "destination_code": "GB",
  "product_code": "NONDOX",
  "booking_date": "2025-12-18",
  "booking_time": "11:30:00",
  "pcs": 1,
  "shipment_value": 100,
  "shipment_value_currency": "INR",
  "actual_weight": 2,
  "shipment_invoice_no": "INV001",
  "shipment_invoice_date": "2025-12-18",
  "shipment_content": "Books",
  "entry_type": 2,
  "api_service_code": "D3",
  "shipper_name": "Test Shipper",
  "shipper_company_name": "Test Company",
  "shipper_contact_no": "0123456789",
  "shipper_email": "test@test.com",
  "shipper_address_line_1": "Address",
  "shipper_city": "Mumbai",
  "shipper_state": "MH",
  "shipper_country": "IN",
  "shipper_zip_code": "400001",
  "shipper_gstin_type": "Aadhaar Number",
  "shipper_gstin_no": "123456781234",
  "consignee_name": "Receiver",
  "consignee_company_name": "Receiver Co",
  "consignee_contact_no": "9999999999",
  "consignee_email": "recv@test.com",
  "consignee_address_line_1": "UK Address",
  "consignee_city": "London",
  "consignee_country": "GB",
  "consignee_zip_code": "SW1A1AA",
  "docket_items": [
    {
      "actual_weight": 2,
      "length": 10,
      "width": 10,
      "height": 10,
      "number_of_boxes": 1
    }
  ]
}
```

---

## Notes
- All dates must be `YYYY-MM-DD`
- Weight is always in KG
- Dimensions are in CM
- Missing conditional fields will cause validation errors

---

## Support
- Sales: ashish@itdservices.in
- Support: virag@itdservices.in
- Website: https://www.itdservices.in

