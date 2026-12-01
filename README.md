# servicio-safe-star
Template used for private Alicorp demo

Setup Steps:
  1. Create copy of github repository
  2. Create an internal Workspace
  3. Add json to Workspace to have collections

  ```
  {
  "info": {
    "_postman_id": "2c4b7860-07d1-46d5-b409-d87e3031de1d",
    "name": "API de Servicio SafeStar",
    "description": "## Overview\n\nThe **SafeStar Service API** is a microservice owned by the **Platform Engineering team at PostVehicle Enterprises**. It is responsible for tracking driver and vehicle safety metrics and generating personalized **Driver Messages** — customized feedback that helps drivers understand their safety performance and how to improve.\n\nSafeStar operates as a dedicated safety layer within PostVehicle's microservices architecture. Driver and Vehicle entity management are handled by separate upstream services (the **Driver Service** and **Vehicle Service** respectively), while SafeStar focuses exclusively on safety profiling, scanning, reporting, and display.\n\n### Key Capabilities\n\n- **Driver Safety Profiles** — Create, retrieve, update, and delete safety profiles linked to drivers managed in the Driver Service.\n    \n- **Vehicle Safety Profiles** — Create, retrieve, update, and delete safety profiles linked to vehicles managed in the Vehicle Service, including OBD-II diagnostic codes and sensor status.\n    \n- **Safety Scans** — Trigger asynchronous safety scan runs that evaluate a driver-vehicle pairing, check run status, and cancel in-progress runs.\n    \n- **Diagnostic Reporting** — Generate, retrieve, and send diagnostic reports for a vehicle.\n    \n- **Driver Message Display** — Retrieve a customized safety message for a driver-vehicle pair once safety checks are complete.\n    \n\n---\n\n## Getting Started\n\n### Prerequisites\n\nBefore using the SafeStar Service API, ensure you have:\n\n1. A **Driver ID** from the Driver Service for the driver you want to work with.\n    \n2. A **Vehicle ID** from the Vehicle Service for the vehicle you want to work with.\n    \n3. A valid **API key** to authenticate requests.\n    \n\n### Authentication\n\nAll requests are authenticated using an **API key** passed as the `X-API-Key` request header. The collection is pre-configured to read this from the `vault:apiKey` vault variable.\n\nSet your API key in the Postman Vault:\n\n- Open the **Vault** panel in Postman and add a secret named `apiKey` with your API key value.\n    \n\n### Environments\n\nThe collection uses a `{{baseUrl}}` environment variable for the base URL. Three environments are available:\n\n| Environment | Description |\n| --- | --- |\n| **Local** | Points to the Postman mock server for local development and testing |\n| **Test** | For integration testing against the test environment |\n| **Prod** | For production use |\n\nSelect the appropriate environment from the environment selector before sending requests.\n\n### Typical Workflow\n\nFollow these steps to get a customized Driver Message for a driver-vehicle pair:\n\n**1\\. Create a Driver Safety Profile**  \n`POST {{baseUrl}}/driver/:id`  \nRegister a safety profile for a driver using their Driver Service ID.\n\n**2\\. Create a Vehicle Safety Profile**  \n`POST {{baseUrl}}/vehicle/:id`  \nRegister a safety profile for a vehicle using their Vehicle Service ID. Include vehicle sensor statuses (TPMS, airbags, battery, etc.) and any active OBD-II diagnostic codes.\n\n**3\\. Run a Safety Scan**  \n`POST {{baseUrl}}/run`  \nTrigger an asynchronous safety scan for the driver-vehicle pair. Returns a run ID.\n\n**4\\. Check Run Status**  \n`GET {{baseUrl}}/run/:id`  \nPoll the status of the safety scan using the run ID returned in step 3. Wait until the scan is complete before proceeding.\n\n**5\\. Get the Driver Message Display**  \n`GET {{baseUrl}}/display`  \nOnce safety checks are complete, retrieve the personalized Driver Message for the driver-vehicle pair.\n\n**6\\. Generate a Diagnostic Report** _(optional)_  \n`POST {{baseUrl}}/diagnostics/generate/:vehicleId`  \nGenerate a full diagnostic report for the vehicle.\n\n**7\\. Retrieve & Send the Report** _(optional)_  \nUse `GET {{baseUrl}}/diagnostics/:id` to retrieve the report and `POST {{baseUrl}}/diagnostics/send/:id` to send it.\n\n---",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
    "_exporter_id": "60381463",
    "_collection_link": "https://go.postman.co/collection/60381463-2c4b7860-07d1-46d5-b409-d87e3031de1d?source=collection_link"
  },
  "item": [
    {
      "name": "Driver Safety",
      "item": [
        {
          "name": "Create Driver Safety Profile",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              },
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"profileId\": \"1\",\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 100,\n  \"hardStops\": 0,\n  \"speeding\": 0,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}",
              "options": {
                "raw": {
                  "headerFamily": "json",
                  "language": "json"
                }
              }
            },
            "url": {
              "raw": "{{baseUrl}}/driver/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "driver",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1001"
                }
              ]
            }
          },
          "response": [
            {
              "name": "201 Created - Profile Created",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 100,\n  \"hardStops\": 0,\n  \"speeding\": 0,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Created",
              "code": 201,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"profileId\": \"1\",\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 100,\n  \"hardStops\": 0,\n  \"speeding\": 0,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}"
            },
            {
              "name": "409 Conflict - Profile Already Exists",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Conflict",
              "code": 409,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"PROFILE_ALREADY_EXISTS\",\n    \"message\": \"A safety profile already exists for this driver.\",\n    \"details\": {\n      \"driverId\": 1002,\n      \"existingProfileId\": \"2\"\n    }\n  }\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        },
        {
          "name": "Update Driver Safety Profile",
          "request": {
            "method": "PUT",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/driver/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "driver",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1001"
                }
              ]
            }
          },
          "response": [
            {
              "name": "200 OK - Profile Updated",
              "originalRequest": {
                "method": "PUT",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  },
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 95,\n  \"hardStops\": 0,\n  \"speeding\": 1,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}",
                  "options": {
                    "raw": {
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "OK",
              "code": 200,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"profileId\": \"1\",\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 95,\n  \"hardStops\": 0,\n  \"speeding\": 1,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}"
            },
            {
              "name": "400 Bad Request - Validation Error",
              "originalRequest": {
                "method": "PUT",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  },
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 110,\n  \"hardStops\": 0,\n  \"speeding\": 1,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}",
                  "options": {
                    "raw": {
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Bad Request",
              "code": 400,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"VALIDATION_ERROR\",\n    \"message\": \"Request body failed validation.\",\n    \"details\": {\n      \"fields\": [\n        {\n          \"field\": \"safetyScore\",\n          \"issue\": \"must be an integer between 0 and 100\"\n        }\n      ]\n    }\n  }\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "PUT",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"driver\": {\n    \"firstName\": \"Alex\",\n    \"lastName\": \"Johnson\",\n    \"license\": {\n      \"issueDate\": \"2022-05-14\",\n      \"expiry\": \"2026-05-14\",\n      \"issuingState\": \"CA\",\n      \"restrictions\": [\n        \"B\"\n      ]\n    },\n    \"email\": \"alex.johnson@example.com\"\n  },\n  \"safetyScore\": 95,\n  \"hardStops\": 0,\n  \"speeding\": 1,\n  \"nightDrives\": 0,\n  \"weather\": 0,\n  \"ignoredWarnings\": 0\n}",
                  "options": {
                    "raw": {
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        },
        {
          "name": "Delete Driver Safety Profile",
          "request": {
            "method": "DELETE",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/driver/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "driver",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1001"
                }
              ]
            }
          },
          "response": [
            {
              "name": "404 Not Found - Profile Missing",
              "originalRequest": {
                "method": "DELETE",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Not Found",
              "code": 404,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"PROFILE_NOT_FOUND\",\n    \"message\": \"No safety profile found for the specified driver.\",\n    \"details\": {\n      \"driverId\": \"1001\"\n    }\n  }\n}"
            },
            {
              "name": "204 No Content - Profile Deleted",
              "originalRequest": {
                "method": "DELETE",
                "header": [],
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "No Content",
              "code": 204,
              "_postman_previewlanguage": "text",
              "header": [],
              "cookie": [],
              "body": " "
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "DELETE",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/driver/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "driver",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1001"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        }
      ]
    },
    {
      "name": "Vehicle Safety",
      "item": [
        {
          "name": "Safety Scan",
          "item": [
            {
              "name": "Run",
              "request": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"vehicle\": \"1002\",\n  \"driver\": \"1001\"\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/run",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "run"
                  ]
                }
              },
              "response": [
                {
                  "name": "201 - Run started successfully",
                  "originalRequest": {
                    "method": "POST",
                    "header": [
                      {
                        "key": "Content-Type",
                        "value": "application/json"
                      },
                      {
                        "key": "Accept",
                        "value": "application/json"
                      }
                    ],
                    "body": {
                      "mode": "raw",
                      "raw": "{\n  \"vehicle\": \"1002\",\n  \"driver\": \"1001\"\n}",
                      "options": {
                        "raw": {
                          "headerFamily": "json",
                          "language": "json"
                        }
                      }
                    },
                    "url": {
                      "raw": "{{baseUrl}}/run",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run"
                      ]
                    }
                  },
                  "status": "Created",
                  "code": 201,
                  "_postman_previewlanguage": "json",
                  "header": [
                    {
                      "key": "Content-Type",
                      "value": "application/json"
                    }
                  ],
                  "cookie": [],
                  "body": "{\n  \"run\": \"1\",\n  \"status\": \"QUEUED\"\n}"
                },
                {
                  "name": "500 - Unexpected Error",
                  "originalRequest": {
                    "method": "POST",
                    "header": [
                      {
                        "key": "Content-Type",
                        "value": "application/json"
                      },
                      {
                        "key": "Accept",
                        "value": "application/json"
                      }
                    ],
                    "body": {
                      "mode": "raw",
                      "raw": "{\n  \"vehicle\": \"1002\",\n  \"driver\": \"1001\"\n}",
                      "options": {
                        "raw": {
                          "headerFamily": "json",
                          "language": "json"
                        }
                      }
                    },
                    "url": {
                      "raw": "{{baseUrl}}/run",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run"
                      ]
                    }
                  },
                  "status": "Internal Server Error",
                  "code": 500,
                  "_postman_previewlanguage": "json",
                  "header": [
                    {
                      "key": "Content-Type",
                      "value": "application/json"
                    }
                  ],
                  "cookie": [],
                  "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
                }
              ]
            },
            {
              "name": "Run Status",
              "request": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/run/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "run",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1"
                    }
                  ]
                }
              },
              "response": [
                {
                  "name": "200 - Completed run retrieved successfully",
                  "originalRequest": {
                    "method": "GET",
                    "header": [
                      {
                        "key": "Accept",
                        "value": "application/json"
                      }
                    ],
                    "url": {
                      "raw": "{{baseUrl}}/run/:id",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run",
                        ":id"
                      ],
                      "variable": [
                        {
                          "key": "id",
                          "value": "1"
                        }
                      ]
                    }
                  },
                  "status": "OK",
                  "code": 200,
                  "_postman_previewlanguage": "json",
                  "header": [
                    {
                      "key": "Content-Type",
                      "value": "application/json"
                    }
                  ],
                  "cookie": [],
                  "body": "{\n  \"run\": \"1\",\n  \"status\": \"COMPLETE\"\n}"
                },
                {
                  "name": "200 - Completed run retrieved successfully",
                  "originalRequest": {
                    "method": "GET",
                    "header": [
                      {
                        "key": "Accept",
                        "value": "application/json"
                      }
                    ],
                    "url": {
                      "raw": "{{baseUrl}}/run/:id",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run",
                        ":id"
                      ],
                      "variable": [
                        {
                          "key": "id",
                          "value": "1"
                        }
                      ]
                    }
                  },
                  "status": "OK",
                  "code": 200,
                  "_postman_previewlanguage": "json",
                  "header": [
                    {
                      "key": "Content-Type",
                      "value": "application/json"
                    }
                  ],
                  "cookie": [],
                  "body": "{\n  \"run\": \"1\",\n  \"status\": \"COMPLETE\"\n}"
                },
                {
                  "name": "500 - Unexpected Error",
                  "originalRequest": {
                    "method": "GET",
                    "header": [
                      {
                        "key": "Accept",
                        "value": "application/json"
                      }
                    ],
                    "url": {
                      "raw": "{{baseUrl}}/run/:id",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run",
                        ":id"
                      ],
                      "variable": [
                        {
                          "key": "id",
                          "value": "1"
                        }
                      ]
                    }
                  },
                  "status": "Internal Server Error",
                  "code": 500,
                  "_postman_previewlanguage": "json",
                  "header": [
                    {
                      "key": "Content-Type",
                      "value": "application/json"
                    }
                  ],
                  "cookie": [],
                  "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
                }
              ]
            },
            {
              "name": "Cancel Run",
              "request": {
                "method": "DELETE",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/run/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "run",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1"
                    }
                  ]
                }
              },
              "response": [
                {
                  "name": "204 - Run cancelled successfully",
                  "originalRequest": {
                    "method": "DELETE",
                    "header": [],
                    "url": {
                      "raw": "{{baseUrl}}/run/:id",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run",
                        ":id"
                      ],
                      "variable": [
                        {
                          "key": "id",
                          "value": "1"
                        }
                      ]
                    }
                  },
                  "status": "OK",
                  "code": 200,
                  "_postman_previewlanguage": "text",
                  "header": [],
                  "cookie": [],
                  "body": ""
                },
                {
                  "name": "500 - Unexpected Error",
                  "originalRequest": {
                    "method": "DELETE",
                    "header": [
                      {
                        "key": "Accept",
                        "value": "application/json"
                      }
                    ],
                    "url": {
                      "raw": "{{baseUrl}}/run/:id",
                      "host": [
                        "{{baseUrl}}"
                      ],
                      "path": [
                        "run",
                        ":id"
                      ],
                      "variable": [
                        {
                          "key": "id",
                          "value": "1"
                        }
                      ]
                    }
                  },
                  "status": "Internal Server Error",
                  "code": 500,
                  "_postman_previewlanguage": "json",
                  "header": [
                    {
                      "key": "Content-Type",
                      "value": "application/json"
                    }
                  ],
                  "cookie": [],
                  "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
                }
              ]
            }
          ]
        },
        {
          "name": "Create Vehicle Safety Profile",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              },
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"vin\": \"1HGCM82633A004352\",\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": true,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}",
              "options": {
                "raw": {
                  "headerFamily": "json",
                  "language": "json"
                }
              }
            },
            "url": {
              "raw": "{{baseUrl}}/vehicle/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "vehicle",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1002"
                }
              ]
            }
          },
          "response": [
            {
              "name": "201 Created - Vehicle Profile Created",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"vin\": \"1HGCM82633A004352\",\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": true,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Created",
              "code": 201,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"vehicleId\": \"2a8d3c55-0f3a-4c31-8a2a-3f2fd3a33d2d\",\n  \"profileId\": \"aa7f3f4a-6d6d-4b39-a11a-3cf8c9fe0a5b\",\n  \"createdAt\": \"2026-03-12T10:25:01.000Z\",\n  \"updatedAt\": \"2026-03-12T10:25:01.000Z\",\n  \"status\": \"ACTIVE\",\n  \"riskScore\": 12,\n  \"vin\": \"1HGCM82633A004352\",\n  \"make\": \"Toyota\",\n  \"model\": \"Camry\",\n  \"year\": 2021,\n  \"metrics\": {\n    \"hardCorneringEvents\": 0,\n    \"hardBrakingEvents\": 0,\n    \"speedingEvents\": 0\n  }\n}"
            },
            {
              "name": "400 Bad Request - Validation Error",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"vin\": \"1HGCM82633A004352\",\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": true,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Bad Request",
              "code": 400,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"VALIDATION_ERROR\",\n    \"message\": \"Request body failed validation.\",\n    \"details\": {\n      \"fields\": [\n        {\n          \"field\": \"vin\",\n          \"issue\": \"must be 17 characters\"\n        }\n      ]\n    }\n  }\n}"
            },
            {
              "name": "409 Conflict - Profile Already Exists",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"vin\": \"1HGCM82633A004352\",\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": true,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Conflict",
              "code": 409,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"PROFILE_ALREADY_EXISTS\",\n    \"message\": \"A safety profile already exists for this vehicle.\",\n    \"details\": {\n      \"vehicleId\": 1002,\n      \"existingProfileId\": \"2\",\n      \"vin\": \"1HGCM82633A004352\"\n    }\n  }\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"vin\": \"1HGCM82633A004352\",\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": true,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "javascript",
              "header": [],
              "cookie": [],
              "body": "{\n    \"error\": {\n        \"code\": \"UNEXPECTED_ERROR\",\n        \"message\": \"An unexpected error occurred.\",\n        \"details\": {}\n    }\n}"
            }
          ]
        },
        {
          "name": "Retrieve Vehicle Safety Profile",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/vehicle/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "vehicle",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1002"
                }
              ]
            }
          },
          "response": [
            {
              "name": "200 OK - Vehicle Profile Found",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "OK",
              "code": 200,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"vehicle\": {\n    \"id\": 123,\n    \"vin\": \"1HGCM82633A004352\",\n    \"make\": \"Honda\",\n    \"model\": \"Accord\",\n    \"year\": 2020,\n    \"mileage\": 45000\n  },\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": true,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}"
            },
            {
              "name": "404 Not Found - Vehicle Profile Missing",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Not Found",
              "code": 404,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"VEHICLE_PROFILE_NOT_FOUND\",\n    \"message\": \"No safety profile found for the specified vehicle.\",\n    \"details\": {\n      \"vehicleId\": \"1002\"\n    }\n  }\n}"
            },
            {
              "name": "404 Not Found - Vehicle Profile Missing",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Not Found",
              "code": 404,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"VEHICLE_PROFILE_NOT_FOUND\",\n    \"message\": \"No safety profile found for the specified vehicle.\",\n    \"details\": {\n      \"vehicleId\": \"1002\"\n    }\n  }\n}"
            },
            {
              "name": "Retrieve Vehicle Safety Profile",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        },
        {
          "name": "Update Vehicle Safety Profile",
          "request": {
            "method": "PATCH",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              },
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"newCode\": false\n}",
              "options": {
                "raw": {
                  "headerFamily": "json",
                  "language": "json"
                }
              }
            },
            "url": {
              "raw": "{{baseUrl}}/vehicle/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "vehicle",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1002"
                }
              ]
            }
          },
          "response": [
            {
              "name": "200 OK - Vehicle Profile Updated",
              "originalRequest": {
                "method": "PATCH",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"newCode\": false\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "OK",
              "code": 200,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"vin\": \"1HGCM82633A004352\",\n  \"tpms\": \"OK\",\n  \"tailLights\": \"OK\",\n  \"oilPressure\": \"OK\",\n  \"sensors\": \"OK\",\n  \"defrost\": \"OK\",\n  \"airbags\": \"OK\",\n  \"battery\": \"OK\",\n  \"newCode\": false,\n  \"activeCodes\": [\n    \"P0300\",\n    \"P0420\",\n    \"P0455\",\n    \"P0171\",\n    \"P0128\"\n  ]\n}"
            },
            {
              "name": "400 Bad Request - Validation Error",
              "originalRequest": {
                "method": "PATCH",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"newCode\": false\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Bad Request",
              "code": 400,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"VALIDATION_ERROR\",\n    \"message\": \"Request body failed validation.\",\n    \"details\": {\n      \"fields\": [\n        {\n          \"field\": \"battery\",\n          \"issue\": \"value must be an enum: [OK, LOW, ERR]\"\n        }\n      ]\n    }\n  }\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "PATCH",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n  \"newCode\": false\n}",
                  "options": {
                    "raw": {
                      "headerFamily": "json",
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        },
        {
          "name": "Delete Vehicle Safety Profile",
          "request": {
            "method": "DELETE",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/vehicle/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "vehicle",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1002"
                }
              ]
            }
          },
          "response": [
            {
              "name": "404 Not Found - Vehicle Profile Missing",
              "originalRequest": {
                "method": "DELETE",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Not Found",
              "code": 404,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"VEHICLE_PROFILE_NOT_FOUND\",\n    \"message\": \"No safety profile found for the specified vehicle.\",\n    \"details\": {\n      \"vehicleId\": \"1002\"\n    }\n  }\n}"
            },
            {
              "name": "204 No Content - Vehicle Profile Deleted",
              "originalRequest": {
                "method": "DELETE",
                "header": [],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "No Content",
              "code": 204,
              "_postman_previewlanguage": "text",
              "header": [],
              "cookie": [],
              "body": " "
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "DELETE",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/vehicle/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "vehicle",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        }
      ]
    },
    {
      "name": "Display",
      "item": [
        {
          "name": "Get message display upon completed safety checks",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              },
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/display",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "display"
              ]
            }
          },
          "response": [
            {
              "name": "200 - Display custom message after successful run",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/display",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "display"
                  ]
                }
              },
              "status": "OK",
              "code": 200,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"message\": \" Hey {{driverFirstName}} ! Safety score: 100 - perfect drive vibes 😄 Keep it up: smooth accel/brake + stay alert. New codes found: P0300(misfire), P0420(catalyst), P0455(EVAP leak—check gas cap), P0171(lean), P0128(coolant/thermostat). 📅 Book service soon to avoid mpg drop. 🔧\",\n  \"html\": \"<div>🚗✅ Hey {{driverFirstName}} \\\"\\\"! Safety score: <b>100</b>—perfect drive vibes 😄 Keep it up: smooth accel/brake + stay alert. New codes found: <b>P0300</b>(misfire), <b>P0420</b>(catalyst), <b>P0455</b>(EVAP leak—check gas cap), <b>P0171</b>(lean), <b>P0128</b>(coolant/thermostat). 📅 Book service soon to avoid mpg drop. 🔧</div>\"\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json"
                  },
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/display",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "display"
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        }
      ]
    },
    {
      "name": "Reporting",
      "item": [
        {
          "name": "Run diagnostic and generate report",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/diagnostics/generate/:vehicleId",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "diagnostics",
                "generate",
                ":vehicleId"
              ],
              "variable": [
                {
                  "key": "vehicleId",
                  "value": "1002"
                }
              ]
            }
          },
          "response": [
            {
              "name": "201 - Diagnostic report generated successfully",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/diagnostics/generate/:vehicleId",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "diagnostics",
                    "generate",
                    ":vehicleId"
                  ],
                  "variable": [
                    {
                      "key": "vehicleId",
                      "value": "1002"
                    }
                  ]
                }
              },
              "status": "Created",
              "code": 201,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"status\": \"queued\",\n  \"id\": \"1\"\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/diagnostics/generate/:vehicleId",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "diagnostics",
                    "generate",
                    ":vehicleId"
                  ],
                  "variable": [
                    {
                      "key": "vehicleId",
                      "value": "1003"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        },
        {
          "name": "Retrieve diagnostic report",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/diagnostics/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "diagnostics",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1"
                }
              ]
            }
          },
          "response": [
            {
              "name": "200 - Report sucessfully retrieve",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/diagnostics/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "diagnostics",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1"
                    }
                  ]
                }
              },
              "status": "OK",
              "code": 200,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"id\": \"{{$pathSegments '1'}}\",\n  \"status\": \"success\",\n  \"report\": {\n    \"timestamp\": \"2026-03-13T10:15:00Z\",\n    \"status\": \"FAILED\",\n    \"job\": {\n      \"jobId\": \"JOB-784512\",\n      \"type\": \"VehicleSafetyScan\",\n      \"completed\": true,\n      \"durationMs\": 4823,\n      \"apiVersion\": \"v2.4.1\"\n    },\n    \"vehicle\": {\n      \"id\": 1,\n      \"vin\": \"1HGCM82633A004352\",\n      \"make\": \"Honda\",\n      \"model\": \"Accord\",\n      \"year\": 2020,\n      \"mileage\": 45000\n    },\n    \"checks\": {\n      \"tpms\": {\n        \"status\": \"OK\",\n        \"severity\": \"NONE\"\n      },\n      \"tailLights\": {\n        \"status\": \"OK\",\n        \"severity\": \"NONE\"\n      },\n      \"oilPressure\": {\n        \"status\": \"OK\",\n        \"severity\": \"NONE\"\n      },\n      \"sensors\": {\n        \"status\": \"OK\",\n        \"severity\": \"NONE\"\n      },\n      \"defrost\": {\n        \"status\": \"OK\",\n        \"severity\": \"NONE\"\n      },\n      \"airbags\": {\n        \"status\": \"OK\",\n        \"severity\": \"NONE\"\n      },\n      \"battery\": {\n        \"status\": \"OK\",\n        \"voltage\": 12.6,\n        \"severity\": \"NONE\"\n      }\n    },\n    \"diagnostics\": {\n      \"newCodeDetected\": true,\n      \"activeCodes\": [\n        {\n          \"code\": \"P0300\",\n          \"description\": \"Random/Multiple Cylinder Misfire Detected\",\n          \"severity\": \"CRITICAL\",\n          \"recommendedAction\": \"Inspect ignition system, spark plugs, and fuel injectors immediately.\"\n        },\n        {\n          \"code\": \"P0420\",\n          \"description\": \"Catalyst System Efficiency Below Threshold\",\n          \"severity\": \"MAJOR\",\n          \"recommendedAction\": \"Inspect catalytic converter and oxygen sensors.\"\n        },\n        {\n          \"code\": \"P0455\",\n          \"description\": \"Evaporative Emission System Leak (Large Leak)\",\n          \"severity\": \"MAJOR\",\n          \"recommendedAction\": \"Check fuel cap, EVAP hoses, and purge valve.\"\n        },\n        {\n          \"code\": \"P0171\",\n          \"description\": \"System Too Lean (Bank 1)\",\n          \"severity\": \"MAJOR\",\n          \"recommendedAction\": \"Inspect for vacuum leaks and check fuel delivery system.\"\n        },\n        {\n          \"code\": \"P0128\",\n          \"description\": \"Coolant Thermostat Temperature Below Regulating Temperature\",\n          \"severity\": \"MODERATE\",\n          \"recommendedAction\": \"Inspect thermostat and coolant temperature sensor.\"\n        }\n      ],\n      \"failureReason\": \"Active diagnostic trouble codes detected during safety scan.\"\n    },\n    \"summary\": {\n      \"overallSafetyStatus\": \"NOT SAFE TO RELEASE\",\n      \"criticalIssues\": 1,\n      \"majorIssues\": 3,\n      \"moderateIssues\": 1,\n      \"notes\": \"Vehicle passed physical safety component checks but failed due to active engine diagnostic trouble codes.\"\n    }\n  }\n}"
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "GET",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/diagnostics/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "diagnostics",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        },
        {
          "name": "Send diagnostic report",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/diagnostics/send/:id",
              "host": [
                "{{baseUrl}}"
              ],
              "path": [
                "diagnostics",
                "send",
                ":id"
              ],
              "variable": [
                {
                  "key": "id",
                  "value": "1"
                }
              ]
            }
          },
          "response": [
            {
              "name": "204 - Report sent successfully",
              "originalRequest": {
                "method": "POST",
                "header": [],
                "url": {
                  "raw": "{{baseUrl}}/diagnostics/send/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "diagnostics",
                    "send",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1"
                    }
                  ]
                }
              },
              "status": "No Content",
              "code": 204,
              "_postman_previewlanguage": "text",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": ""
            },
            {
              "name": "500 - Unexpected Error",
              "originalRequest": {
                "method": "POST",
                "header": [
                  {
                    "key": "Accept",
                    "value": "application/json"
                  }
                ],
                "url": {
                  "raw": "{{baseUrl}}/diagnostics/send/:id",
                  "host": [
                    "{{baseUrl}}"
                  ],
                  "path": [
                    "diagnostics",
                    "send",
                    ":id"
                  ],
                  "variable": [
                    {
                      "key": "id",
                      "value": "1"
                    }
                  ]
                }
              },
              "status": "Internal Server Error",
              "code": 500,
              "_postman_previewlanguage": "json",
              "header": [
                {
                  "key": "Content-Type",
                  "value": "application/json"
                }
              ],
              "cookie": [],
              "body": "{\n  \"error\": {\n    \"code\": \"UNEXPECTED_ERROR\",\n    \"message\": \"An unexpected error occurred.\",\n    \"details\": {}\n  }\n}"
            }
          ]
        }
      ]
    }
  ],
  "auth": {
    "type": "jwt",
    "jwt": [
      {
        "key": "algorithm",
        "value": "HS256",
        "type": "string"
      },
      {
        "key": "secret",
        "value": "{{jwtSecret}}",
        "type": "string"
      },
      {
        "key": "isSecretBase64Encoded",
        "value": false,
        "type": "boolean"
      },
      {
        "key": "addTokenTo",
        "value": "header",
        "type": "string"
      },
      {
        "key": "payload",
        "value": "{}",
        "type": "string"
      },
      {
        "key": "queryParamKey",
        "value": "token",
        "type": "string"
      },
      {
        "key": "header",
        "value": "{}",
        "type": "string"
      },
      {
        "key": "headerPrefix",
        "value": "Bearer",
        "type": "string"
      }
    ]
  },
  "variable": [
    {
      "key": "baseUrl",
      "value": "{{baseUrl}}"
    }
  ]
}
  ```
