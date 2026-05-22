Harris County Probate Properties - Single Family Residential
==========================================================

Files included:
1. harris_county_probate_properties.xlsx - Excel spreadsheet with probate property data
2. harris_county_probate_properties_for_google_sheets.csv - CSV file for import into Google Sheets

Google Sheets Import Instructions:
1. Go to https://sheets.google.com/ and sign in to your Google account
2. Create a new spreadsheet
3. Click on File > Import
4. Select the 'Upload' tab
5. Select the harris_county_probate_properties_for_google_sheets.csv file
6. In the Import file settings, select 'Replace spreadsheet'
7. Make sure 'Yes - detect automatically' is selected for separator type
8. Click 'Import data'

Data Description:
- Case_Number: Probate court case number
- File_Date: Date the probate case was filed
- Court: Probate court number
- Estate_Name: Name of the deceased person's estate
- Property_Address: Address of the single family residential property
- Property_Type: Type of property (all are Single Family Residential)
- Executor_Name: Name of the executor of the estate
- Executor_Address: Contact address for the executor

This data includes single family residential properties in probate in Harris County, Texas
from the previous month to present, with executor contact information.

## Setup

Follow these steps to configure Claude Desktop with the MCP servers:

### 1. Install Claude Desktop

Download and install Claude Desktop from [claude.ai/download](https://claude.ai/download).

### 2. Install Docker

1. Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/)
2. Install and start Docker Desktop
3. Verify the MCP gateway works by running:
   ```bash
   docker run --rm mcp/gateway --help
   ```

### 3. Copy Configuration File

Copy `claude_desktop_config.json` to the Claude Desktop configuration directory:

**Windows:**
```powershell
copy claude_desktop_config.json "%APPDATA%\Claude\claude_desktop_config.json"
```

**macOS:**
```bash
cp claude_desktop_config.json ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

> **Note:** Replace the `<your_key>` placeholders in the config file with your actual API keys before copying.

### 4. Restart Claude Desktop

Quit Claude Desktop completely and reopen it. The MCP servers will be loaded automatically on startup. You can verify the servers are connected by checking the MCP server status in Claude Desktop's settings.
