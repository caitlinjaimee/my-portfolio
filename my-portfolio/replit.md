# A Step Out of the Dark - Static Website

## Overview
This is a static HTML website for "A Step Out of the Dark", a non-profit foundation focused on raising awareness about accessibility tools for the blind and promoting guide dog adoption programs.

## Project Structure
- **index.html** - Home page (main landing page)
- **about.html** - About Us page with mission and vision
- **projects.html** - Current projects (Road-Friendly Tools & Guide Dog Program)
- **contact.html** - Contact information and social media links
- **enquiry.html** - Contact form for getting involved
- **CSS/style.css** - Main stylesheet with foundation's color scheme
- **Images/** - Contains stock photos of guide dogs and accessibility imagery
- **server.py** - Python HTTP server for development and deployment

## Technical Setup
- **Language**: Static HTML/CSS with Python HTTP server
- **Port**: 5000 (configured for Replit proxy)
- **Host**: 0.0.0.0 (allows external access through Replit)
- **Deployment**: Configured for autoscale deployment

## Recent Changes (Sep 26, 2025)
- Migrated from GitHub import to Replit environment
- Fixed file structure and moved from subdirectory to root
- Updated all CSS paths from `css/` to `CSS/` to match actual directory
- Fixed image paths from Windows absolute paths to relative paths
- Added missing form tag in enquiry.html
- Renamed HTML files to match navigation links
- Set up Python HTTP server with cache control headers
- Configured deployment settings for production

## Architecture
- Simple static website served via Python's built-in HTTP server
- No external dependencies or frameworks
- Self-contained with local images and stylesheets
- Mobile-responsive design with viewport meta tags