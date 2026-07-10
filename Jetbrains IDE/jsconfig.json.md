# jsconfig.json

jsconfig别名映射，@/\*映射到src/\*  
```json
{
  "compilerOptions": {
    "baseUrl": "./",
    "paths": {
        "@/*": ["src/*"]
    }
  },
  "exclude": ["node_modules", "dist"]
}
```
