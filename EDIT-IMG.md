
# EDIT IMG - Color Manipulation Tool

<img width="1773" height="494" alt="EditImg8" src="https://github.com/user-attachments/assets/424b35ea-4c19-4182-8f5d-dca5ba002a80" />


## Overview

Magic Lens is an interactive image editing application that enables users to perform advanced region-based image modifications using polygon selections. Users can selectively adjust RGB color channels, isolate portions of an image through polygon-based resizing, maintain editing history, undo previous actions, and export processed images.

The application is designed around a non-destructive editing workflow, allowing users to create multiple versions of an image while preserving the complete edit history for future revisions and recovery.

---

# Key Features

## Image Upload and Canvas Rendering

Users can upload an image and immediately view it on the editing canvas.

### Capabilities
- Upload image files for editing.
- Display uploaded images on an interactive canvas.
- Use the canvas as the primary workspace for all editing operations.
- Continue editing across multiple image versions without re-uploading the original image.

---

## RGB Channel Adjustment

Magic Lens provides independent control over the Red, Green, and Blue color channels.

### RGB Controls
- Red (R) adjustment slider
- Green (G) adjustment slider
- Blue (B) adjustment slider

### Features
- Real-time RGB manipulation.
- Pixel-level color modification.
- Dynamic image preview while adjusting values.
- Separate control for each color channel.

### Current Value Display
Each slider displays its current value beside the control, allowing precise monitoring of applied adjustments.

### Direct Numeric Input
Users can directly enter RGB values in text fields instead of dragging sliders.

Benefits:
- Improved precision.
- Faster adjustment for specific values.
- Consistency between slider movement and manual value entry.

### Reset Channels
The **Reset Channels** button restores all RGB values to their default state.

Reset Values:
- Red = 0
- Green = 0
- Blue = 0

The image is immediately refreshed to reflect the reset configuration.

---

# Polygon-Based Selection System

Magic Lens uses polygon selections for both color editing and resize operations.

## Creating a Polygon

Users can create custom selection regions by clicking multiple points on the image.

### Workflow
1. Click multiple locations on the image.
2. Each click creates a polygon vertex.
3. Consecutive vertices are connected.
4. A polygon is formed around the selected region.

This allows highly accurate selection of irregular shapes.

---

## Selection Modes

After creating a polygon, users can choose one of two selection sources:

### Original

Uses the original uploaded image as the reference for subsequent operations.

Use Cases:
- Restart editing from the untouched source image.
- Compare edits with the original image state.
- Reapply corrections from a clean baseline.

### Latest

Uses the most recent edited version of the image as the reference.

Use Cases:
- Incremental editing.
- Progressive image enhancement.
- Building multiple modifications on previously edited regions.

---

## Visual Selection Feedback

When a polygon is selected:

- The selected area is highlighted.
- A shadow or overlay appears on the polygon.
- Users can visually verify the selection before applying operations.

This reduces editing mistakes and improves usability.

---

## Deselect Operation

The Deselect function removes:

- Polygon vertices.
- Polygon boundaries.
- Active region selections.

Users can immediately create a new selection after deselecting.

---

# Region-Based RGB Editing

Magic Lens supports color modifications that affect only selected portions of an image.

## Selective Editing Workflow

1. Create a polygon selection.
2. Choose Original or Latest mode.
3. Adjust RGB values.
4. Review the selected region.
5. Click Apply.

### Behavior

Only pixels inside the selected polygon are modified.

Pixels outside the polygon remain untouched.

This enables highly targeted color correction and enhancement.

---

## Original-Based Editing

When Original mode is selected:

- Pixel values are retrieved from the original image.
- RGB modifications are calculated from the original pixel values.
- Previous edits within that region are ignored.

Benefits:
- Non-destructive correction.
- Easy comparison with source imagery.
- Reliable restoration workflow.

---

## Latest-Based Editing

When Latest mode is selected:

- Pixel values are retrieved from the most recently edited image.
- RGB adjustments build upon previous modifications.
- Editing becomes cumulative.

Benefits:
- Supports progressive enhancement.
- Allows multiple refinement cycles.
- Enables layered adjustments.

---

# Apply Operation

Once editing parameters are configured, users click Apply.

### Apply Actions

The system:

- Processes the polygon selection.
- Applies RGB modifications.
- Generates a new image version.
- Updates the canvas display.
- Records the operation in the image history.

The updated image immediately becomes available for additional editing.

---

# Polygon-Based Resize and Mask Operation

Magic Lens supports polygon-driven image extraction and resizing.

This operation differs from RGB editing because it is intended to isolate image regions rather than modify colors.

## Resize Workflow

1. Create a polygon selection.
2. Choose Original or Latest mode.
3. Click Resize.
4. Review the generated boundary.
5. Click Apply.

---

## Boundary Generation

After selecting Resize:

- A square boundary is generated.
- The polygon region is enclosed within the boundary.
- The boundary serves as the output canvas for the resized image.

---

## Polygon Isolation

When Resize is applied:

### Preserved Content
- The selected polygon remains intact.
- Original image details inside the polygon are preserved.

### Removed Content
- Unselected image regions are clipped.
- Content outside the resize area is removed.

---

## Transparent Background Support

Within the generated boundary:

- Polygon content remains visible.
- Areas outside the polygon become transparent.

The result is effectively a cutout image containing only the selected subject or region.

Use Cases:
- Object extraction.
- Region isolation.
- Asset preparation.
- Transparent PNG generation.

---

# Version History and Undo

Magic Lens maintains a complete editing history.

Every Apply operation generates a new image version.

## Stored Information

Each history entry records:

- Image snapshot
- Width
- Height
- Polygon coordinates
- Red value
- Green value
- Blue value

---

## Snapshot System

The application keeps a complete snapshot of every editing state.

Snapshots support:

- Undo operations
- Recovery of previous edits
- Version comparison
- Historical export

---

## Undo Function

Users can revert to earlier image states through the Undo mechanism.

### Benefits

- Recover accidental changes.
- Compare different edit versions.
- Restore previous image states without losing work.

---

# Database Persistence

Each completed Apply operation creates a new database entry.

Stored information includes:

- Image data
- Polygon coordinates
- RGB values
- Canvas dimensions
- Associated image version

This persistent storage serves as the foundation for:

- Version management
- Undo functionality
- Historical image retrieval

---

# Image Download and Export

Magic Lens supports exporting both current and historical image versions.

## Download Options

Users may download:

- The latest image version.
- A previously restored version obtained through Undo.

---

## Custom File Names

Before downloading, users provide a file name.

Examples:

- Portrait_Final
- Product_Cutout
- Landscape_Version3

This helps organize generated outputs.

---

## Download Location

Downloaded files are saved inside the dedicated:

**MagicLens**

directory.

This centralizes all exported image assets in a single location.

---

# Complete User Workflow

## Color Editing Workflow

1. Upload image.
2. Create polygon selection.
3. Select Original or Latest mode.
4. Adjust RGB values.
5. Click Apply.
6. Review updated image.
7. Continue editing or download the result.

---

## Resize Workflow

1. Upload image.
2. Create polygon selection.
3. Select Original or Latest mode.
4. Click Resize.
5. Review boundary preview.
6. Click Apply.
7. Generate isolated image with transparent background.
8. Download or continue editing.

---

# Summary

Magic Lens combines polygon-based image selection, RGB channel manipulation, resize and masking operations, version history management, undo functionality, database-backed state tracking, and image export capabilities into a unified editing environment.

Its key strength is the ability to perform highly targeted edits on custom polygon regions while maintaining a complete non-destructive editing history throughout the image processing lifecycle.



