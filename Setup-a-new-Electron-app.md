## Follow these steps to create an app called WorkLife

### 1. Initialize the project folder

```bash
mkdir WorkLife
cd WorkLife
npm init
npm i electron-prebuilt --save-dev
```

### 2. Update package.json
Add a startup script to package.json's `scripts` field.
```sh
  "start": "electron ."
```