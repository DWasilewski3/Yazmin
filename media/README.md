# Media Folder Structure

This folder contains all media assets for the Alex Chen Architecture & Design portfolio.

## 📁 Folder Structure

```
media/
├── projects/                    # Project-specific media
│   ├── shed-aquarium/          # Individual project folders
│   ├── shape-form-development/
│   ├── container-home/
│   └── lotus-temple/
├── assets/                      # General portfolio assets
│   ├── images/                 # General images (logo, studio, etc.)
│   ├── videos/                 # General videos
│   └── documents/              # PDFs, brochures, etc.
├── templates/                   # Template files
│   └── project-template.json   # JSON template for project metadata
└── README.md                   # This file
```

## 🎯 Project Folder Structure

Each project folder follows this structure:

```
project-name/
├── images/                     # Project images
│   ├── hero/                   # Main hero images
│   ├── gallery/                # Gallery images
│   ├── details/                # Detail shots
│   ├── process/                # Construction/process photos
│   └── plans/                  # Architectural plans/drawings
├── videos/                     # Project videos
│   ├── walkthrough/            # Building walkthroughs
│   ├── process/                # Construction timelapses
│   └── interviews/             # Client/architect interviews
├── models/                     # 3D models
│   ├── sketchup/               # SketchUp files
│   ├── revit/                  # Revit files
│   ├── rhino/                  # Rhino files
│   └── renders/                # Rendered images from 3D models
├── documents/                  # Project documents
│   ├── specifications/         # Technical specifications
│   ├── presentations/          # Client presentations
│   └── publications/           # Published articles
└── metadata.json              # Project metadata (see template)
```

## 📋 File Naming Convention

- Use lowercase letters and hyphens for file names
- Include project name prefix: `project-name-description.jpg`
- Use descriptive names: `lotus-temple-exterior-hero.jpg`
- Include dimensions for images: `lotus-temple-interior-1920x1080.jpg`
- Use version numbers for iterations: `lotus-temple-v2-final.skp`

## 🖼️ Image Specifications

### Hero Images
- **Resolution**: 1920x1080px minimum
- **Format**: JPG for photos, PNG for graphics with transparency
- **File size**: Under 2MB for web optimization

### Gallery Images
- **Resolution**: 1200x800px minimum
- **Format**: JPG
- **File size**: Under 1MB

### Detail Images
- **Resolution**: 800x600px minimum
- **Format**: JPG
- **File size**: Under 500KB

## 🎥 Video Specifications

### Walkthrough Videos
- **Resolution**: 1920x1080px (Full HD)
- **Format**: MP4
- **Duration**: 30-60 seconds
- **File size**: Under 50MB

### Process Videos
- **Resolution**: 1280x720px (HD)
- **Format**: MP4
- **Duration**: 1-3 minutes
- **File size**: Under 100MB

## 📐 3D Model Specifications

### SketchUp Files
- **Format**: .skp
- **Polygon count**: Under 1M polygons for web viewing
- **Textures**: Include texture files in separate folder

### Rendered Images
- **Resolution**: 1920x1080px minimum
- **Format**: JPG or PNG
- **Lighting**: Include multiple lighting scenarios

## 📄 JSON Metadata Structure

Each project includes a `metadata.json` file with comprehensive project information. See `templates/project-template.json` for the complete structure.

## 🔧 Usage Instructions

1. **Create Project Folder**: Use the project name as folder name
2. **Organize Media**: Place files in appropriate subfolders
3. **Update Metadata**: Fill out the JSON template with project details
4. **Optimize Files**: Compress images and videos for web use
5. **Update Portfolio**: Reference media files in HTML/CSS

## 📱 Web Integration

To use these media files in your portfolio:

```html
<!-- Example image reference -->
<img src="media/projects/lotus-temple/images/hero/lotus-temple-exterior-hero.jpg" 
     alt="Lotus Temple Exterior View">

<!-- Example video reference -->
<video src="media/projects/lotus-temple/videos/walkthrough/lotus-temple-walkthrough.mp4" 
       controls></video>
```

## 🎨 Asset Management Tips

- **Backup**: Keep original high-resolution files in a separate backup folder
- **Version Control**: Use version numbers for iterative designs
- **Metadata**: Always fill out the JSON template for each project
- **Optimization**: Compress files for web while maintaining quality
- **Organization**: Use consistent naming conventions across all projects
