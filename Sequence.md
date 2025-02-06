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

## Todo追加/編集

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API
    participant DB
    participant S3

    User->>UI: Request Adding/Modifying Todo
    UI->>API: Request Adding/Modifying  Todo
    API->>DB: Insert/Update Todo
    DB-->>API: Return Result
    API-->>UI: Return Result
    UI-->>User: Return Result
```

## Todoへのファイル添付

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API
    participant DB
    participant S3

    User->>UI: Request Attaching a file to Todo
    UI->>API: Request Attaching a file to Todo
    API->>DB: Insert file info
    DB-->>API: Return Result
    API->>S3: Upload file
    S3-->>API: Return Result
    API-->>UI: Return Result
    UI-->>User: Return Result
```