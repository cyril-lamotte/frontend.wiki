
> https://marketplace.visualstudio.com/items?itemName=liximomo.sftp

## Configuration

> Commande `SFTP: Config`

```json
{
  "name": "project",
  "host": "url.project.local",
  "protocol": "sftp",
  "port": 22,
  "username": "vagrant",
  "password": "vagrant",
  "remotePath": "/projet/project/drupal",
  "uploadOnSave": true,
  "syncOption": {
    "update": true,
    "delete": true
  },
  "watcher": {
    "files": "[!.git][!node_modules]**",
    "autoUpload": true,
    "autoDelete": true
  },
  "ignore": [
    ".vscode",
    ".git",
    ".DS_Store",
    "node_modules"
  ]
}

}
```