# HTML and CSS Example

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Learning Log</title>
    <style>
      body {
        margin: 0;
        min-height: 100vh;
        display: grid;
        place-items: center;
        background: #f3f4f6;
        font-family: Arial, sans-serif;
      }

      .card {
        width: min(400px, 90%);
        padding: 24px;
        border-radius: 12px;
        background: white;
        box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
        text-align: center;
      }

      h1 {
        margin-top: 0;
        color: #2563eb;
      }

      button {
        padding: 10px 16px;
        border: none;
        border-radius: 6px;
        background: #2563eb;
        color: white;
        cursor: pointer;
      }
    </style>
  </head>
  <body>
    <main class="card">
      <h1>Learning Log</h1>
      <p>Welcome to day 01.</p>
      <button type="button">Get started</button>
    </main>
  </body>
</html>
```
