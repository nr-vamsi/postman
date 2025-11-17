# Quick Start Guide

Get started with Postman collections in 5 minutes!

## For Users: Importing Collections

### 1. Download a Collection

Clone or download this repository:
```bash
git clone https://github.com/nr-vamsi/postman.git
cd postman
```

### 2. Import to Postman

1. Open Postman
2. Click **Import** button (top left)
3. Click **Choose Files**
4. Navigate to `collections/O2C/`
5. Select the collection file (e.g., `example-o2c-template.postman_collection.json`)
6. Click **Import**

### 3. Set Up Environment

1. In Postman, click **Environments** (left sidebar)
2. Click **+** to create a new environment
3. Add these variables:
   - `base_url` - Your API base URL (e.g., `https://api.example.com`)
   - `username` - Your username
   - `password` - Your password (keep this in a local environment, don't commit)
   - `auth_token` - Will be set automatically after login
4. Select your environment from the dropdown (top right)

### 4. Run Requests

1. Open the imported collection
2. Start with the **Authentication > Login** request
3. Click **Send**
4. The auth token will be saved automatically
5. Continue with other requests in order

## For Contributors: Adding Collections

### Quick Steps

1. **Export from Postman**:
   - Collection → ⋯ → Export → Collection v2.1

2. **Name the file**:
   - Format: `[area]-[description].postman_collection.json`
   - Example: `order-management-v1.postman_collection.json`

3. **Remove sensitive data**:
   - Search and replace API keys, passwords, tokens
   - Use `{{variable}}` placeholders

4. **Add to repository**:
   ```bash
   git checkout -b add-my-collection
   cp ~/Downloads/my-collection.json collections/O2C/
   git add collections/O2C/my-collection.postman_collection.json
   git commit -m "Add [Collection Name]"
   git push origin add-my-collection
   ```

5. **Create Pull Request** on GitHub

## Tips

### Using Variables

Replace hardcoded values with variables:
- `https://api.example.com` → `{{base_url}}`
- Your API key → `{{api_key}}`
- Order IDs → `{{order_id}}`

### Running Multiple Requests

Use the **Collection Runner**:
1. Click the collection name
2. Click **Run**
3. Select environment
4. Click **Run [Collection Name]**

### Saving Responses

Automatically save values for next requests:
```javascript
// In the Tests tab:
var jsonData = pm.response.json();
pm.environment.set("order_id", jsonData.orderId);
```

## Common Issues

### "Could not get response"
- Check your `base_url` environment variable
- Verify network connectivity
- Check if the API is running

### "Unauthorized" / 401 Error
- Run the Authentication > Login request first
- Check that `auth_token` variable is set
- Verify credentials in environment variables

### Variables not working
- Ensure you've selected an environment (top right dropdown)
- Verify variable names match exactly (case-sensitive)
- Check variable scope (environment vs collection)

## Next Steps

- Read the full [README.md](README.md) for detailed documentation
- Check [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines
- Browse [collections/O2C/README.md](collections/O2C/README.md) for O2C-specific info

## Need Help?

- 📖 [Postman Learning Center](https://learning.postman.com/)
- 💬 Open an issue in this repository
- 👥 Contact the repository maintainers

Happy testing! 🚀
