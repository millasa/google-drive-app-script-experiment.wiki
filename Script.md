function generateListOfFilesAndFolders() {
  try {

    // If you want to search from the top (root) folder, use
    // var parentFolder = DriveApp.getRootFolder();
    
    // If you want a tree of any sub folder, use
    // var parentFolder = DriveApp.getFoldersByName("Folder Name").next();
    // Or
    var parentFolder = DriveApp.getFolderById("0a1B2c3D4e5F6g7H8i9J");
    var parentFolderFiles = parentFolder.getFiles();
    var sheet = SpreadsheetApp.getActiveSheet();
          
    sheet.appendRow(["File", "Folder", "URL"]);

    while (parentFolderFiles.hasNext()) {      
      // Print list of files inside the folder
      var file = parentFolderFiles.next();
      
      data = [
        file.getName(),
        parentFolder, //folder name
        file.getUrl()
      ];
      
      sheet.appendRow(data);         
    };   
    
    getSubFoldersAndFiles(parentFolder);
    
  } catch (e) {
    
    Logger.log(e.toString());
    
  }
};


function getSubFoldersAndFiles(parentFolder) {
  
  var subFolders = parentFolder.getFolders();
  var sheet = SpreadsheetApp.getActiveSheet();  
    
  while (subFolders.hasNext()) {

    var subFolder = subFolders.next();
    var file; 
    var subFolderFiles = subFolder.getFiles();
    
    while (subFolderFiles.hasNext()) {
      
      var file = subFolderFiles.next();
      data = [
        file.getName(),
        subFolder, //folder name
        file.getUrl()
      ];
      sheet.appendRow(data);
      
    }
    
    // Recursive call for any sub-folders
    getSubFoldersAndFiles(subFolder);
    
  }
}