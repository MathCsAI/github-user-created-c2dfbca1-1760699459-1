# GitHub User Profile Viewer

This is a single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap for a responsive and professional design. It allows users to fetch and display the account creation date of any public GitHub user.

## Features

*   **GitHub API Integration**: Fetches user data directly from the GitHub API.
*   **Account Creation Date**: Displays the exact creation date of a GitHub account in YYYY-MM-DD UTC format.
*   **Optional Authentication**: Supports an optional `?token=` query parameter in the URL for authenticated API requests, which helps avoid rate limiting issues for frequent lookups.
*   **Responsive Design**: Built with Bootstrap 5 for a mobile-first and responsive user interface.
*   **Client-Side Only**: Fully functional without any backend server, running entirely in the browser.
*   **Loading & Error Handling**: Provides visual feedback during API calls and displays informative error messages for network issues, invalid usernames, or API errors.
*   **Vanilla Stack**: Uses pure HTML, CSS, and JavaScript with no build tools or complex frameworks.

## How to Run

1.  **Save the file**: Save the `index.html` file to your local machine.
2.  **Open in browser**: Double-click the `index.html` file, or open it with your preferred web browser.

That's it! The application will load directly in your browser.

## Usage

1.  **Enter GitHub Username**: In the input field labeled "GitHub Username", type the username of the GitHub account you want to inspect (e.g., `octocat`, `torvalds`).
2.  **Fetch Date**: Click the "Fetch Creation Date" button.
3.  **View Result**: The account creation date will appear below the form.

### Using a GitHub Personal Access Token (Optional)

To make authenticated requests to the GitHub API, which provides higher rate limits and can be useful for frequent lookups, you can append a `?token=` query parameter to your browser's URL.

1.  **Generate a Token**: Go to your GitHub settings -> Developer settings -> Personal access tokens. Generate a new token (classic) with no scopes required for public user data, or `read:user` if you're fetching your own private data.
2.  **Append to URL**: If you open the app at `file:///path/to/index.html`, you can change the URL in your browser to `file:///path/to/index.html?token=YOUR_GITHUB_TOKEN_HERE`.
    *   **Example**: `file:///C:/Users/YourName/Documents/github-viewer/index.html?token=ghp_YOUR_TOKEN_STRING`

**Note**: Sharing your token publicly is not recommended. This feature is primarily for local development and testing.

## Technical Details

*   **HTML**: Provides the structure of the page.
*   **CSS**: Minimal custom CSS for styling, heavily relies on Bootstrap 5 for responsiveness and aesthetics.
*   **JavaScript**: Handles all client-side logic, including:
    *   DOM manipulation.
    *   Form submission handling.
    *   Parsing URL query parameters for the `token`.
    *   Making `fetch()` requests to `https://api.github.com/users/{username}`.
    *   Processing API responses.
    *   Formatting and displaying the creation date.
    *   Managing loading and error states.
*