Written architecture documentation  
# Employee HR Assistant – Architecture

## 1. Overview

The Employee HR Assistant is an AI agent developed using Microsoft Copilot Studio. It helps employees get answers to common HR-related questions using a connected SharePoint knowledge source.

## 2. Architecture Components

**1. Employee**
- Submits questions about leave policies, work-from-home guidelines, working hours, and HR procedures.

**2. Microsoft Copilot Studio**
- Platform used to create, configure, test, and publish the AI agent.

**3. Employee HR Assistant**
- Main conversational agent that receives employee questions and manages responses.

**4. GPT Chat Latest Model**
- Processes employee questions and generates natural-language responses.

**5. Conversational Boosting**
- Uses generative answers to find relevant information from the configured knowledge source.

**6. SharePoint Knowledge Source**
- Stores the fictional Employee HR Policy Handbook connected to the agent.

**7. Response Generation**
- Uses available HR information to generate a response.
- If the requested information is unavailable, directs the employee to contact HR.

## 3. Workflow

1. Employee asks an HR-related question.
2. The Copilot Studio agent receives the question.
3. The configured model processes the question.
4. Conversational boosting uses the connected knowledge source.
5. Relevant information is retrieved from the SharePoint HR handbook.
6. The agent generates a short response.
7. The employee receives the answer.

## 4. Technologies Used

- Microsoft Copilot Studio
- GPT Chat Latest Model
- SharePoint
- Generative AI
- Knowledge Sources

## 5. Important Note

This project uses a fictional HR policy document for learning and demonstration purposes. It does not connect to actual employee records or approve HR requests.
