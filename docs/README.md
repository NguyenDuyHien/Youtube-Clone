# Video Streaming Platform 

This is an open source video streaming platform built using ReactJS. The application features a user-friendly interface that allows users to browse through various categories of videos, play them in fullscreen mode, and switch between light and dark modes according to their preference.

## Features

- **Responsive Design**: The app has been designed to be responsive across all devices, ensuring optimal viewing experience on desktops, tablets, and smartphones.
- **Fullscreen Mode**: Users can watch videos in fullscreen mode by clicking the 'fullscreen' button next to each video thumbnail.
- **Light & Dark Modes**: The application supports both light and dark modes, which can be toggled from the sidebar or navbar.
- **Video Categories**: Videos are organized into different categories such as Music, Comedy, News, etc., making it easy for users to find what they're looking for.

## Tech Stack

The following technologies were used to build this project:

- **Frontend**: ReactJS
- **Styling**: Tailwind CSS
- **Utilities**: JavaScript (ES6), Fetch API, Moment.js

## Installation Instructions

To get started with this project, follow these steps:

1. Clone the repository: `git clone https://github.com/[username]/video-streaming-platform.git`
2. Install dependencies: `npm install`
3. Start the development server: `npm start`

You should now be able to view the application in your browser at http://localhost:3000/.

## Usage

Once you've installed the dependencies and started the development server, you can use the application to browse and play videos. Here's how:

1. Navigate to the homepage where you'll see thumbnails of videos categorized under different genres.
2. Click on any thumbnail to play the corresponding video in fullscreen mode.
3. To toggle between light and dark modes, click on the 'dark mode' button located in the sidebar or navbar.

## Project Structure

Here's a brief overview of the file structure within this project:

```
src/
├── components/          # React components
│   ├── VideoCard.jsx    # Component for displaying video thumbnails
│   ├── DarkModeButton.jsx # Component for toggling dark mode
│   └── ...               # Other components
├── utils/               # Utility functions
│   ├── convert.js       # Functions for converting data types
│   ├── categories.js    # List of video categories
│   ├── Fetch.js         # Custom fetch function for API calls
│   └── date.js          # Functions for handling dates
└── index.js             # Main entry point of the application
```

## Contributing Guidelines

Contributions to this project are welcome! If you'd like to contribute, please fork the repository and submit a pull request with your changes. Before submitting a pull request, make sure to run the tests (`npm test`) and ensure that your code adheres to the existing coding style and conventions.

Thank you for considering contributing to this project!