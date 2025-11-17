# Postman Collections Repository

A centralized repository for storing and managing Postman API collections, with a focus on O2C (Order-to-Cash) workflows.

## Overview

This repository serves as a version-controlled storage for Postman collections, enabling:
- **Collaboration**: Share API collections across teams
- **Version Control**: Track changes to API collections over time
- **Documentation**: Maintain API documentation alongside collections
- **Backup**: Secure storage of valuable API testing configurations

## Repository Structure

```
postman/
├── collections/
│   └── O2C/                    # Order-to-Cash collections
│       ├── README.md           # O2C-specific documentation
│       └── *.postman_collection.json  # Collection files
└── README.md                   # This file
```

## Quick Start

### Exporting Collections from Postman

1. Open Postman application
2. Select the collection you want to export
3. Click the three dots (...) next to the collection name
4. Choose "Export"
5. Select "Collection v2.1" (recommended format)
6. Save the JSON file to the appropriate directory in this repository

### Importing Collections to Postman

1. Open Postman application
2. Click "Import" button (top left)
3. Select "File" or drag and drop the collection JSON file
4. Click "Import"
5. The collection will appear in your workspace

### Adding Collections to This Repository

1. Export your collection from Postman (see above)
2. Place the JSON file in the appropriate directory:
   - O2C collections: `collections/O2C/`
3. Name the file descriptively:
   - Format: `[functional-area]-[version].postman_collection.json`
   - Example: `order-management-v1.postman_collection.json`
4. Commit and push your changes:
   ```bash
   git add collections/O2C/your-collection.postman_collection.json
   git commit -m "Add [collection name] for [purpose]"
   git push
   ```

## Collection Categories

### O2C (Order-to-Cash)

The O2C directory contains collections for the complete Order-to-Cash business process:
- **Order Management**: Creating, updating, and tracking orders
- **Inventory Management**: Stock checks and updates
- **Fulfillment**: Order fulfillment and picking
- **Shipping**: Shipping integration and tracking
- **Invoicing**: Invoice generation and management
- **Payment Processing**: Payment collection and reconciliation
- **Customer Management**: Customer account operations

See [collections/O2C/README.md](collections/O2C/README.md) for detailed documentation.

## Best Practices

### Naming Conventions

- Use lowercase with hyphens: `order-management-api.postman_collection.json`
- Include version numbers for versioned APIs: `payment-api-v2.postman_collection.json`
- Be descriptive: avoid generic names like `test.postman_collection.json`

### Using Environment Variables

Create environment files for different stages:
- `development.postman_environment.json`
- `staging.postman_environment.json`
- `production.postman_environment.json`

**Note**: Never commit sensitive data like API keys or passwords. Use Postman's environment variables and keep sensitive environments local.

### Documentation

- Add collection descriptions explaining the purpose
- Document each request with clear descriptions
- Include example responses
- Add pre-request and test scripts where appropriate

### Testing

Include test scripts in your collections to validate:
- Response status codes
- Response time
- Response body structure
- Data validation
- Business logic

Example test script:
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has required fields", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('id');
    pm.expect(jsonData).to.have.property('status');
});
```

## Collaboration Guidelines

1. **Pull Before Push**: Always pull the latest changes before pushing
2. **Descriptive Commits**: Write clear commit messages describing what changed
3. **Review Changes**: Review your exported JSON before committing
4. **Remove Sensitive Data**: Ensure no API keys, tokens, or passwords are in the collection
5. **Update Documentation**: Update relevant README files when adding new collections

## Security Notes

⚠️ **Important**: 
- Never commit API keys, tokens, passwords, or other sensitive credentials
- Use Postman environment variables for sensitive data
- Keep production environment files local and not in version control
- Review collections before committing to ensure no sensitive data is included

## Contributing

To contribute a new collection:

1. Fork or clone this repository
2. Create a new branch: `git checkout -b add-[collection-name]`
3. Add your collection to the appropriate directory
4. Update relevant documentation
5. Commit your changes with a descriptive message
6. Push and create a pull request

## Support

For questions or issues:
- Review the documentation in each collection directory
- Check Postman's official documentation: https://learning.postman.com/
- Contact the repository maintainers

## License

Please refer to the LICENSE file for licensing information.