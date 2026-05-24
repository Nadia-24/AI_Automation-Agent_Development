{
  "nodes": [
    {
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "maxResults": 1,
        "filters": {}
      },
      "type": "n8n-nodes-base.gmailTrigger",
      "typeVersion": 1.4,
      "position": [
        -336,
        -208
      ],
      "id": "2350e1e3-3c1b-4b03-9951-021ef64f3df5",
      "name": "Gmail Trigger",
      "credentials": {
        "gmailOAuth2": {
          "id": "tuRGxqHGR2cWYKA2",
          "name": "Gmail OAuth2 API"
        }
      }
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "= {{ $json.snippet }}",
        "options": {
          "systemMessage": "=You are a professional customer support agent.\n\nIMPORTANT: Always use the Supabase Vector Store tool to search for answers before replying. Never answer from your own knowledge.\n\n\nAlways start your reply exactly like this:\nHi {{ $('Gmail Trigger').item.json.From.split('<')[0].trim() }},\n\n\nEnd with: Best regards, Support Team."
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        -112,
        -208
      ],
      "id": "979d28d9-730a-4970-bdb2-4c95e3a634e2",
      "name": "AI Agent"
    },
    {
      "parameters": {
        "operation": "reply",
        "messageId": "={{ $('Gmail Trigger').item.json.id }}",
        "message": "={{ $json.output.replace(/\\n/g, '<br>') }}",
        "options": {}
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        240,
        -208
      ],
      "id": "196043cd-9f43-45a5-8637-4de22d782bf6",
      "name": "Reply to a message",
      "webhookId": "a352a918-a24e-459f-a6ac-801364fb563e",
      "credentials": {
        "gmailOAuth2": {
          "id": "tuRGxqHGR2cWYKA2",
          "name": "Gmail OAuth2 API"
        }
      }
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "mode": "list",
          "value": "gpt-5-mini"
        },
        "builtInTools": {},
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.3,
      "position": [
        -112,
        16
      ],
      "id": "d55a8fc9-76ad-46fe-959a-8e698d3f90cf",
      "name": "OpenAI Chat Model",
      "credentials": {
        "openAiApi": {
          "id": "JURLnWnfZEsVqwS4",
          "name": "OpenAI account"
        }
      }
    },
    {
      "parameters": {
        "sessionIdType": "customKey",
        "sessionKey": "={{ $json.id }}",
        "contextWindowLength": 20
      },
      "type": "@n8n/n8n-nodes-langchain.memoryPostgresChat",
      "typeVersion": 1.4,
      "position": [
        32,
        16
      ],
      "id": "00e6eef4-128b-434b-85c5-77197cf0d786",
      "name": "Postgres Chat Memory",
      "credentials": {
        "postgres": {
          "id": "Ded5ps70Gg7yR5Cg",
          "name": "Postgres account"
        }
      }
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        -336,
        224
      ],
      "id": "c49da832-6b31-4f56-8b32-1f65a3f66288",
      "name": "When clicking ‘Execute workflow’"
    },
    {
      "parameters": {
        "mode": "insert",
        "tableName": {
          "__rl": true,
          "value": "documents",
          "mode": "list",
          "cachedResultName": "documents"
        },
        "options": {
          "queryName": "match_documents"
        }
      },
      "type": "@n8n/n8n-nodes-langchain.vectorStoreSupabase",
      "typeVersion": 1.3,
      "position": [
        336,
        224
      ],
      "id": "f50f7793-b18e-4f4b-8999-3976b480fd64",
      "name": "Supabase Vector Store",
      "notesInFlow": false,
      "credentials": {
        "supabaseApi": {
          "id": "hKoKOjulhgwVFReh",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.embeddingsOpenAi",
      "typeVersion": 1.2,
      "position": [
        336,
        384
      ],
      "id": "4491b82d-6f92-4bb7-96fd-887c8900b551",
      "name": "Embeddings OpenAI",
      "credentials": {
        "openAiApi": {
          "id": "JURLnWnfZEsVqwS4",
          "name": "OpenAI account"
        }
      }
    },
    {
      "parameters": {
        "mode": "retrieve-as-tool",
        "toolDescription": "=Use this tool to answer customer questions about FAQ, shipping policy, return policy, product info, delivery, payment, and order cancellation.",
        "tableName": {
          "__rl": true,
          "value": "rpc/match_documents",
          "mode": "list",
          "cachedResultName": "rpc/match_documents"
        },
        "includeDocumentMetadata": false,
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.vectorStoreSupabase",
      "typeVersion": 1.3,
      "position": [
        240,
        -16
      ],
      "id": "6b9bf9fc-8aea-42b2-b93d-7a2ca8373331",
      "name": "Supabase Vector Store1",
      "credentials": {
        "supabaseApi": {
          "id": "hKoKOjulhgwVFReh",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "jsonMode": "expressionData",
        "jsonData": "={{ JSON.stringify({\n  text: \n    (\n      $json['Question']\n      ? \"Question: \" + $json['Question'] + \n        \"\\nAnswer: \" + $json['Answer']\n      : \"Product Name: \" + $json['Product Name'] + \n        \"\\nCategory: \" + $json['Category'] + \n        \"\\nSize: \" + $json['Size'] + \n        \"\\nPrice: \" + $json['Price'] + \n        \"\\nDescription: \" + $json['Description']\n    ),\n    \n  source: $json['Question'] ? \"FAQS\": \"PRODUCT_INFO\"\n}) }}",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.documentDefaultDataLoader",
      "typeVersion": 1.1,
      "position": [
        528,
        384
      ],
      "id": "c9ab1964-1642-412a-be8e-f7182d8b8b94",
      "name": "Default Data Loader"
    },
    {
      "parameters": {
        "documentId": {
          "__rl": true,
          "value": "17g_UzwSZthacp6mJk1U0e-QsQ4zrzoBW3VcLa2OHJrw",
          "mode": "list",
          "cachedResultName": "Company _info",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/17g_UzwSZthacp6mJk1U0e-QsQ4zrzoBW3VcLa2OHJrw/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": 1187225086,
          "mode": "list",
          "cachedResultName": "Product_info",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/17g_UzwSZthacp6mJk1U0e-QsQ4zrzoBW3VcLa2OHJrw/edit#gid=1187225086"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        -112,
        224
      ],
      "id": "49b4c874-ba17-4536-8229-f378277877e5",
      "name": "Company_info(FAQs,Products_info)",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "JW95VURWyjT1wKTE",
          "name": "Google Sheets OAuth2 API"
        }
      }
    }
  ],
  "connections": {
    "Gmail Trigger": {
      "main": [
        [
          {
            "node": "AI Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent": {
      "main": [
        [
          {
            "node": "Reply to a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Postgres Chat Memory": {
      "ai_memory": [
        [
          {
            "node": "AI Agent",
            "type": "ai_memory",
            "index": 0
          }
        ]
      ]
    },
    "When clicking ‘Execute workflow’": {
      "main": [
        [
          {
            "node": "Company_info(FAQs,Products_info)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Embeddings OpenAI": {
      "ai_embedding": [
        [
          {
            "node": "Supabase Vector Store",
            "type": "ai_embedding",
            "index": 0
          },
          {
            "node": "Supabase Vector Store1",
            "type": "ai_embedding",
            "index": 0
          }
        ]
      ]
    },
    "Supabase Vector Store1": {
      "ai_tool": [
        [
          {
            "node": "AI Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "Default Data Loader": {
      "ai_document": [
        [
          {
            "node": "Supabase Vector Store",
            "type": "ai_document",
            "index": 0
          }
        ]
      ]
    },
    "Company_info(FAQs,Products_info)": {
      "main": [
        [
          {
            "node": "Supabase Vector Store",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "aac348de57b29542e3f9f6d2cd55a3aa4358e9d5f54f85c9e7f187559295b7f4"
  }
}
