# シーケンス図

## Todo 一覧表示

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API
    participant DB
    participant S3

    User->>UI: Request Todo List
    UI->>API: Request Todo List
    API->>DB: Query Todo List
    DB-->>API: Return Todo List
    API->>DB: Query Attachment List
    DB-->>API: Return Attachment List
    API->>API: Issue S3 Presigned URL
    API-->>UI: Return Todo List
    UI-->>User: Return Todo List
```

## S3 ファイル取得

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API
    participant DB
    participant S3

    User->>S3: Request File with Presigned URL
    S3-->>User: Return File
```
