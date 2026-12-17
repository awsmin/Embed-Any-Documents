[![Embed Any Document](https://ps.w.org/embed-any-document/assets/banner-772x250.png)](https://wordpress.org/plugins/embed-any-document/)
# Embed Any Document
**Contributors:** awsmin  
**Tags:** embed documents, upload pdf, embed ppt, document viewer, pdf viewer, pdf viewer plugin, display pdf, embed pdf, embed pdf in wordpress, word, word viewer, word document, embed word, word plugin, doc, doc viewer, docx, docx viewer, excel, excel plugin, xls, xlsx, spreadsheet, embed spreadsheet, powerpoint, powerpoint viewer, ppt, ppt viewer, pptx, image viewer  
**Author URI:** http://awsm.in  
**Requires at least:** 6.0
**Tested up to:** 7.0.3
**Stable tag:** 2.7.15
**License:** GPLv2  

Easiest way to upload and display PDF, MS Office and more documents on your WordPress website using Google Docs Viewer or Microsoft Office Online.

## Summary

Seamlessly embed and display PDF, Microsoft Word, Excel and PowerPoint documents on your WordPress website.

## Description

Embed Any Document WordPress plugin lets you upload and embed your documents easily in your WordPress website without any additional browser plugins like Flash or Acrobat reader. The plugin lets you choose between Google Docs Viewer and Microsoft Office Online to display your documents. 

[Live Demo](http://dev.awsm.in/innovations/embed-any-document-plugin-demo/) 

### Supported file types

* Microsoft Word (docx, docm, dotm, dotx)
* Microsoft Excel (xlsx, xlsb, xls, xlsm)
* Microsoft PowerPoint (pptx, ppsx, ppt, pps, pptm, potm, ppam, potx, ppsm)
* Adobe Portable Document Format (pdf)
* Text files (txt)
* TIFF Images (tif, tiff)
* Adobe Illustrator (ai)
* Scalable Vector Graphics (svg)

### Key Benefits of Embed Any Document WordPress plugin

1. **Easy to Upload and Embed.** Embed Any Document is integrated seamlessly into the post editor. With a click of ‘Add Document’ button it lets you upload documents directly into media library and embed them.

2. **No 3rd party plugin needed.** The plugin uses Google Docs Viewer and Microsoft Office Online’s services to display the documents in your website. You will not require any additional browser plugins to view the documents and you can expect maximum compatibility for your documents.

3. **Option to choose the viewer.** You can choose between Google Docs Viewer and Microsoft Office Online to display your document. If one service is down, you can switch to another easily. 

4. **Cross-browser compatibility.** The viewers are mobile-ready and cross-browser compatible. 

5. **Clean and Minimal UI.** Embed Any Document comes with a clean and clutter-free UI.

### Video Demo

[Watch Demo on YouTube](https://www.youtube.com/watch?v=DUW_aEEcBrI)

For more information and instructions visit [our website](http://awsm.in/embed-any-document/)

### Limitations of the plugin

As a plugin that work entirely depend on third-party cloud services (Google Docs Viewer and Microsoft Office Online), Embed Any Document has it's own limitations like not supporting video/audio playback and animations/transitions in the embedded documents. Please read our [FAQs](http://awsm.in/ead-plus-documentation/#faqs) for details.

This is an [AWSM](https://awsm.in/) Project.


## Installation

1. Upload the entire `embed-any-documents` folder to the `/wp-content/plugins/` directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Done.

Upload or link the documents to your site using the ‘Add Document’ button in the Visual editor. 

## Screenshots
1. **Embed Any Document Gutenberg Block**

[![Document Block](https://ps.w.org/embed-any-document/assets/screenshot-1.gif)](https://wordpress.org/plugins/embed-any-document/)

2. **‘Add Document’ button integrated into WordPress visual editor**

  [![Add Document button](https://ps.w.org/embed-any-document/assets/screenshot-2.png)](https://wordpress.org/plugins/embed-any-document/)

3. **Add document popup**

  [![Add document popup](https://ps.w.org/embed-any-document/assets/screenshot-3.png)](https://wordpress.org/plugins/embed-any-document/)

4. **Add from URL**

  [![Add from URL](https://ps.w.org/embed-any-document/assets/screenshot-4.png)](https://wordpress.org/plugins/embed-any-document/)

5. **Inserting Document**

  [![Inserting Document](https://ps.w.org/embed-any-document/assets/screenshot-5.png)](https://wordpress.org/plugins/embed-any-document/)



## Frequently Asked Questions

* How do I add documents?  
Once the plugin is activated you can find ‘Add Document’ button in your WordPress visual editor. Just click on that and follow your heart.

* File not found error in my localhost site!  
The viewers (Google Docs Viewer and Microsoft Office Online) do not support locally hosted files. Your document has to be available online for the viewers to access.

* I have another question that you must add in your FAQ.  
Great. Send it to ead@awsm.in. We will answer it as soon as we can.

## Changelog

**V 2.7.15 - 2026-12-17**
* IMPROVED: Privacy policy content now lists the third-party viewers used and the data they receive.
* Code improvements.

**V 2.7.14 - 2026-08-07**
* FIX: Stored XSS vulnerability in the bundled PDFObject library.

**V 2.7.13 - 2026-07-15**
* IMPROVED: Updated Block API version to 3.
* FIX: Google Drive upload issue with new API keys.
* Code improvements.

**V 2.7.12 - 2025-12-04**
* Code improvements.

**V 2.7.11 - 2025-11-28**
* FIX: Enhanced sanitization of document embed attributes to prevent XSS.
* Code improvements.

**V 2.7.8 - 2025-09-30**
* FIX: Security vulnerability in PDF embed sanitized.

**V 2.7.7 - 2025-05-02**
* Vulnerability fix.
* Corrected load_plugin_textdomain() for compatibility with WP 6.8+.
* Code improvements.

**V 2.7.6 - 2025-02-14**
* Improved security.
* Code improvements.

**V 2.7.5 - 2025-01-21**
* Security fixes and code improvements.

**V 2.7.4 - 2023-08-07**
* Added: Cookie Policy section.
* Code improvements.

**V 2.7.3 - 2023-07-12**
* Improved security.
* Code improvements.

**V 2.7.2 - 2022-01-30**
* Fixed: Security issue with file uploading.
* Fixed: Document block style issues.

**V 2.7.1 - 2021-12-10**
* Fixed: Fatal error in some installations.
* UI Improvements.

**V 2.7.0 - 2021-08-02**
* Added: Improved Block Design.
* Fixed: Conflict with Lazy loading feature added by some themes and plugins.
* Fixed: Browser viewer fallback for unsupported browsers not working.

**V 2.6.1 - 2020-06-04**
* Fixed: Fatal error during plugin updation in some installations.

**V 2.6.0 - 2020-06-03**
* Added: Browser Based viewer.
* Fixed: Document Block automatic reload issue in Gutenberg editor.
* Fixed: Preloader for Google viewer not hiding in some installations when document is loaded.
* Fixed: Cache 'off' setting not working when 'Google' viewer is selected.
* Improved: AMP support.
* Other bug fixes and improvements.

**V 2.5.0 - 2020-05-08**
* Added: Pre-load screen for Google Docs viewer with reload and open in new tab options for better user experience.
* Fixed: Conflict with other modals generated by ThickBox.
* Other minor bug fixes and style improvements.

**V 2.4.1 - 2018-12-10**
* Fixed: Blank screen in visual mode of the classic editor plugin

**V 2.4 - 2018-12-06**
* Added Gutenberg Support. New Document Block is added.
* Fixed: Disabled Microsoft viewer support for unsupported extensions
* Fixed: Localization issues

**V 2.3.2 - 2018-01-24**
* Focus added when modal window opens

**V 2.3.1 - 2017-06-28**
* Minor bug fixes and enhancements

View complete Changelog in [CHANGELOG.MD](https://github.com/awsmin/Embed-Any-Documents/blob/master/CHANGELOG.md)