
## 📑 Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Cost Considerations](#cost-considerations)
- [Live Demo](#live-demo)
- [Project Documentation](#project-documentation)
- [Future Improvements](#future-improvements)

 ## Project Overview
 roundbox-ai-customer-support-chatbot
This project is a production-ready AI-powered customer support chatbot designed for RoundBox Nigeria.  It automates responses to common customer inquiries, captures qualified leads, and escalates complex  requests to human support when necessary.

## Problem Statement
RoundBox receives frequent customer inquiries regarding services, pricing, and business hours. 
Manual handling of these requests leads to delayed responses, missed leads, and increased workload 
for the support team, especially outside business hours.

## Solution Overview

The chatbot provides a 24/7 conversational interface on the RoundBox website that:
- Instantly answers frequently asked questions
- Collects customer contact information for lead generation
- Escalates conversations to human agents when required
- Scales automatically based on traffic using AWS serverless services

## Key Features
- Natural language understanding using Amazon Lex
- Secure backend powered by AWS Lambda and API Gateway
- conversation flow using Bedrock
- Serverless, pay-as-you-go architecture
- Deployed and accessible via a public URL

## Architecture
  ![Architecture Diagram](roundbox_architecture.png)

## Technology Stack
Frontend:
- React
- s3 + cloudfront

Backend:
- Amazon Lex (V2)
- AWS Lambda (Node.js 20)
- Amazon API Gateway (HTTP API)
- Bedrock

Deployment:
- cloudfront


## Cost Considerations
The solution uses a serverless, pay-as-you-go model. 
There are no fixed infrastructure costs, making it cost-effective for small 
and medium-sized businesses while remaining scalable for higher traffic.

## Live Demo
🔗 Live URL: https://d3gouzaii2mfd0.cloudfront.net/

## Project Documentation
## Project Documentation

- [Statement of Work (SOW)](https://docs.google.com/document/d/1tjDESO3EVgoGvI46gnODqmPp5KUUZFV3nwmWTkAMBVU/edit?tab=t.yez7em3unmej)
- [Standard Operating Procedure (SOP)](https://docs.google.com/document/d/1tjDESO3EVgoGvI46gnODqmPp5KUUZFV3nwmWTkAMBVU/edit?tab=t.k7msgxwnic00)
- [Project Scoping Document](https://docs.google.com/document/d/1tjDESO3EVgoGvI46gnODqmPp5KUUZFV3nwmWTkAMBVU/edit?tab=t.64oy65i9zfic)
- [Delivery Checklist](https://docs.google.com/document/d/1tjDESO3EVgoGvI46gnODqmPp5KUUZFV3nwmWTkAMBVU/edit?tab=t.o1u74dm53ac0)

## Future Improvements
- CRM integration
- WhatsApp channel support
- Analytics dashboard for customer interactions
- Multi-language support

