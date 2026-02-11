# n8n Workflow Automation: Auto Sort Google Drive Files into Folders by File Type

## Objective:
Automate the sorting of files uploaded to Google Drive into specific folders based on file type (images, videos, sheets, documents, etc.) and create the folder if it doesn't already exist.

## Workflow Overview:
1. **Trigger Node:** Detect new file uploads on Google Drive.
2. **Check File Type:** Use the file extension or MIME type to identify the file's category (image, video, spreadsheet, document, etc.).
3. **Check Folder Existence:** Verify if the corresponding folder (images, videos, sheets, documents, etc.) exists in Google Drive.
4. **Create Folder (if needed):** If the folder doesn't exist, create a new folder for that file type.
5. **Move File to Folder:** Move the file into the identified or newly created folder.

## Step-by-Step Workflow in n8n:

### 1. Trigger Node (Google Drive - New File)
- Set up the **Google Drive Trigger** to listen for newly uploaded files in a specific folder (e.g., a "root" folder or a folder where all new uploads are placed).

### 2. File Type Identification (Code or IF Node)
- Check the file's **MIME type** or **extension**. 
- Example conditions:
  - `.jpg`, `.png`, `.gif`, `.jpeg` → **Images**
  - `.mp4`, `.avi`, `.mov` → **Videos**
  - `.xlsx` → **Sheets**
  - `.docx`, `.pdf` → **Documents**

### 3. Check Folder Existence (Google Drive - Search for Folder)
- Use the **Google Drive Search Node** to check if a folder for the specific file type already exists (e.g., "Images", "Videos").
- You can use the folder name (e.g., "Images") as the search criteria.

### 4. Create Folder (Google Drive - Create Folder, Conditional)
- If the folder doesn't exist, use the **Create Folder Node** to create a new folder for the file type (e.g., "Images", "Videos", etc.).

### 5. Move File to Correct Folder (Google Drive - Move File)
- Use the **Google Drive - Move File** node to move the newly uploaded file into its corresponding folder (created or existing).

## Example of File Types and Corresponding Folders:
- **Images Folder:** `.jpg`, `.png`, `.jpeg`, `.gif`
- **Videos Folder:** `.mp4`, `.avi`, `.mov`
- **Sheets Folder:** `.xlsx`
- **Documents Folder:** `.docx`, `.pdf`

## Additional Considerations:
- **File Naming:** Ensure that the file naming convention doesn't interfere with sorting, as this will help in organizing files more effectively.
- **Error Handling:** Implement a **Catch Node** for error handling to ensure smooth execution and error alerts if something goes wrong.
- **Testing:** Test with different file types and folder names to confirm that files are sorted correctly and that new folders are created only when needed.
