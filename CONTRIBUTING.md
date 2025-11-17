# Contributing to Postman Collections Repository

Thank you for contributing to this repository! This guide will help you add and maintain Postman collections effectively.

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/nr-vamsi/postman.git
   cd postman
   ```

2. **Create a new branch**:
   ```bash
   git checkout -b add-[your-collection-name]
   ```

## Adding a New Collection

### Step 1: Export from Postman

1. Open the Postman application
2. Navigate to the collection you want to export
3. Click the three dots (...) next to the collection name
4. Select "Export"
5. Choose **Collection v2.1** format (recommended)
6. Save the file with a descriptive name

### Step 2: Prepare the Collection File

1. **Naming Convention**:
   - Use lowercase with hyphens
   - Include the functional area
   - Add version if applicable
   - Format: `[functional-area]-[description]-[version].postman_collection.json`
   - Examples:
     - `order-management-api-v1.postman_collection.json`
     - `payment-processing-v2.postman_collection.json`
     - `customer-service-api.postman_collection.json`

2. **Review the File**:
   - Open the JSON file in a text editor
   - Search for and remove any sensitive information:
     - API keys
     - Passwords
     - Tokens
     - Personal data
     - Internal URLs (if applicable)
   - Replace sensitive values with environment variables like `{{api_key}}`

### Step 3: Place in the Correct Directory

- For O2C collections: `collections/O2C/`
- For other categories, create a new directory under `collections/`

### Step 4: Add Documentation

If your collection is the first in a new category:

1. Create a `README.md` in the category directory
2. Include:
   - Purpose of the collections in this category
   - How to use them
   - Required environment variables
   - Any special setup instructions

### Step 5: Commit and Push

```bash
# Add your files
git add collections/O2C/your-collection.postman_collection.json

# Commit with a descriptive message
git commit -m "Add [Collection Name] for [Purpose]

- Brief description of what this collection does
- Key endpoints included
- Any special notes"

# Push to your branch
git push origin add-[your-collection-name]
```

### Step 6: Create a Pull Request

1. Go to the repository on GitHub
2. Click "New Pull Request"
3. Select your branch
4. Fill in the PR template with:
   - Description of the collection
   - Purpose and use cases
   - Testing performed
   - Any dependencies or requirements

## Best Practices

### Collection Organization

- **Use Folders**: Group related requests in folders
- **Logical Naming**: Use clear, descriptive names for requests
- **Order Matters**: Arrange requests in a logical workflow order

### Documentation

- **Collection Description**: Add a comprehensive description at the collection level
- **Request Descriptions**: Document each request's purpose
- **Parameter Documentation**: Explain query parameters, path variables, and body fields
- **Example Responses**: Include sample responses where helpful

### Using Variables

Use variables for values that change between environments:

```javascript
// Instead of hardcoding:
"url": "https://api.example.com/v1/orders"

// Use variables:
"url": "{{base_url}}/{{api_version}}/orders"
```

Common variables:
- `{{base_url}}` - API base URL
- `{{api_version}}` - API version
- `{{auth_token}}` - Authentication token
- `{{environment}}` - Environment name (dev, staging, prod)

### Test Scripts

Add test scripts to validate responses:

```javascript
// Status code test
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Response structure test
pm.test("Response has required fields", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('id');
    pm.expect(jsonData).to.have.property('status');
});

// Response time test
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// Save variables for subsequent requests
var jsonData = pm.response.json();
pm.environment.set("order_id", jsonData.orderId);
```

### Pre-request Scripts

Use pre-request scripts for setup tasks:

```javascript
// Generate timestamp
pm.environment.set("timestamp", new Date().toISOString());

// Generate UUID
pm.environment.set("request_id", pm.variables.replaceIn('{{$guid}}'));

// Set dynamic values
pm.environment.set("current_date", new Date().toLocaleDateString());
```

## Security Guidelines

### DO NOT Commit

- ❌ API keys or tokens
- ❌ Passwords or credentials
- ❌ Personal data
- ❌ Internal/confidential URLs
- ❌ Private certificates

### DO Use

- ✅ Environment variables for sensitive data
- ✅ Placeholder values like `{{api_key}}`
- ✅ Generic example data
- ✅ Public/demo endpoints for examples

### Before Committing

Run this checklist:

1. [ ] Searched for API keys (search for common patterns)
2. [ ] Replaced passwords with `{{password}}`
3. [ ] Replaced tokens with `{{auth_token}}`
4. [ ] Removed any personal or customer data
5. [ ] Verified no sensitive URLs are hardcoded
6. [ ] Tested the collection works with environment variables

## Updating Existing Collections

When updating a collection:

1. **Export the latest version** from Postman
2. **Review changes** before committing:
   ```bash
   git diff collections/O2C/your-collection.postman_collection.json
   ```
3. **Write a descriptive commit message** explaining what changed:
   ```bash
   git commit -m "Update Order Management API collection
   
   - Add new endpoint for order cancellation
   - Update authentication to use OAuth 2.0
   - Fix test scripts for order status check"
   ```

## Version Control

### Major Changes

For significant updates (new major version, breaking changes):
- Consider keeping the old version as a separate file
- Example: `order-api-v1.postman_collection.json` and `order-api-v2.postman_collection.json`

### Commit Messages

Use clear, descriptive commit messages:

**Good**:
```
Add Payment Processing API collection

- Includes endpoints for payment creation, verification, and refunds
- Contains test scripts for validating payment flows
- Uses environment variables for API keys and endpoints
```

**Not ideal**:
```
Add collection
```

## Testing Your Changes

Before submitting:

1. **Import the collection** back into Postman to verify it works
2. **Run the requests** with appropriate environment variables
3. **Verify test scripts** execute correctly
4. **Check documentation** is clear and complete

## Getting Help

If you need assistance:

1. Check the [main README](README.md) for general guidance
2. Review the [O2C README](collections/O2C/README.md) for O2C-specific help
3. Look at existing collections as examples
4. Contact the repository maintainers

## Code Review Process

Pull requests will be reviewed for:

1. **Security**: No sensitive data committed
2. **Organization**: Proper file naming and directory structure
3. **Documentation**: Clear descriptions and instructions
4. **Quality**: Well-structured requests with appropriate tests
5. **Completeness**: All necessary information provided

## Questions?

Feel free to open an issue for:
- Questions about contributing
- Suggestions for improving this guide
- Reporting problems with existing collections

Thank you for contributing! 🚀
