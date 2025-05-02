## 別ホスト経由でのファイルアクセス例（簡易）：

```mermaid
flowchart LR

    subgraph 192.168.1.100
        subgraph WebServer [Web Server<br/>localhost:8080]
        end
        subgraph FileSystem [File System]
        end
        subgraph EagleApp [Eagle App<br/>localhost:41595]
        end
    end

    subgraph 192.168.1.101
        subgraph MCPServer [MCP Server<br/>localhost:8000]
        end
    end

    subgraph 192.168.1.xxx
        subgraph MCPClient [MCP Client]
        end
    end

    EagleApp ==> MCPServer e1@==> MCPClient
    MCPClient e2@==> MCPServer ==> EagleApp
    EagleApp ==> FileSystem
    FileSystem ==> EagleApp
    WebServer == mount ==> FileSystem
    MCPClient == HTTP ==> WebServer

    e1@{ animate: true }
    e2@{ animate: true }
```

> [!WARNING]
> security risk