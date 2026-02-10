# Serverless-To-Do-List-Application-AWS-Cloud-Web-Development
• Developed a serverless To-Do List application using AWS services for scalable task management. • Implemented backend APIs using AWS Lambda and API Gateway, with DynamoDB for task storage. • Deployed the frontend on Amazon S3 and integrated secure communication between frontend and backend. 

AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: Serverless To-Do App Backend

Globals:
  Function:
    Runtime: nodejs18.x
    Timeout: 10
    MemorySize: 128

Resources:

  TodosTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: Todos
      AttributeDefinitions:
        - AttributeName: userId
          AttributeType: S
        - AttributeName: todoId
          AttributeType: S
      KeySchema:
        - AttributeName: userId
          KeyType: HASH
        - AttributeName: todoId
          KeyType: RANGE
      BillingMode: PAY_PER_REQUEST

  GetTodosFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: functions/
      Handler: getTodos.handler
      Policies:
        - DynamoDBReadPolicy:
            TableName: Todos
      Events:
        ApiGet:
          Type: Api
          Properties:
            Path: /todos
            Method: GET
            Auth:
              Authorizer: CognitoAuth

  AddTodoFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: functions/
      Handler: addTodo.handler
      Policies:
        - DynamoDBWritePolicy:
            TableName: Todos
      Events:
        ApiPost:
          Type: Api
          Properties:
            Path: /todos
            Method: POST
            Auth:
              Authorizer: CognitoAuth

  DeleteTodoFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: functions/
      Handler: deleteTodo.handler
      Policies:
        - DynamoDBCrudPolicy:
            TableName: Todos
      Events:
        ApiDelete:
          Type: Api
          Properties:
            Path: /todos/{id}
            Method: DELETE
            Auth:
              Authorizer: CognitoAuth

  UpdateTodoFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: functions/
      Handler: updateTodo.handler
      Policies:
        - DynamoDBCrudPolicy:
            TableName: Todos
      Events:
        ApiPut:
          Type: Api
          Properties:
            Path: /todos/{id}
            Method: PUT
            Auth:
              Authorizer: CognitoAuth

  CognitoAuth:
    Type: AWS::Serverless::Api
    Properties:
      Name: ServerlessTodoApi
      StageName: prod
      Auth:
        DefaultAuthorizer: CognitoAuthorizer
        Authorizers:
          CognitoAuthorizer:
            UserPoolArn: arn:aws:cognito-idp:ap-south-1:<YOUR_ACCOUNT_ID>:userpool/<YOUR_USERPOOL_ID>

Outputs:
  ApiURL:
    Description: "API Gateway endpoint"
    Value: !Sub "https://${ServerlessTodoApi}.execute-api.${AWS::Region}.amazonaws.com/prod/todos"
