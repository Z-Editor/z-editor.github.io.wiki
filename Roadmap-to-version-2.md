This document outlines the phases for migrating the current version of the Z-Editor to a modern JavaScript stack ✨.

---

## **Phase 1: Modern Skeleton and Setup**

1. **Initialize the Application with Vite**  
   Begin by creating a fresh project using [Vite](https://vitejs.dev/), a fast build tool that provides a modern developer experience with optimized development and production builds.

2. **Minimize Dependencies**  
   A key goal of this rewrite is to reduce unnecessary dependencies, such as `lodash`. Keeping the dependency list lean is crucial for performance and maintainability.

3. **Introduce TypeScript for Type-Safety**  
   Migrate the project to TypeScript for a more type-safe approach, improving developer experience by catching type errors early and reducing runtime issues.

4. **Switch from Draft.js to ProseMirror**  
   Replace the deprecated `draft.js` with [ProseMirror](https://github.com/ProseMirror/prosemirror), which offers a highly customizable and modular approach with fewer dependencies. Other suitable alternatives to consider include:
   - [Tiptap](https://tiptap.dev/): A rich-text editor built on top of ProseMirror with additional features.
   - [Lexical](https://github.com/facebook/lexical): A highly performant text editor from Facebook.
   
5. **Phase 1 Goals**  
   - Complete the project skeleton setup.
   - Define essential dependencies.
   - Configure TypeScript and set up the basic project structure.

---

## **Phase 2: Core Features Implementation**

1. **Add Basic Schema Blocks**  
   Start by defining and integrating the core schema blocks for the editor, which will serve as the foundation for content creation.

2. **Implement Rich Text Editing Features**  
   Add basic rich-text editor functionality (e.g., bold, italics, headings). Ensure seamless integration of the ProseMirror editor with the overall application.

3. **Add WYSIWYG Input Controls**  
   Include user-friendly WYSIWYG (What You See Is What You Get) buttons for text formatting, aligning, and other common editing actions.

4. **Enable Document Download Functionality**  
   Provide users with the option to download their content in z file format.

5. **Add Upload Document Functionality**  
   Implement features that allow users to upload and edit existing documents.

6. **Enable Document Printing**  
   Integrate a print functionality that allows users to directly print(download) the documents they have created or edited.

---

## **Phase 3: CI/CD and Documentation**

1. **Set Up Continuous Integration (CI) with GitHub Actions**  
   Create a modern CI/CD pipeline using **GitHub Actions** to automate testing, building, and deployment. Consider deploying to **GitHub Pages** for easy hosting and distribution.

2. **Complete GitHub Wiki**  
   Finalize documentation by updating the GitHub Wiki with comprehensive instructions, guides, and usage examples for the newly developed Z-Editor.

---

By following this phased approach, the Z-Editor will be modernized with an updated tech stack, better performance, and improved usability for both developers and users. Each phase focuses on incremental improvements to ensure a smooth transition from the old codebase to a new, efficient system.
