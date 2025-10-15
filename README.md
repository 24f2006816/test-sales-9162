# Sales 9162 Web Application

This is a simple, single-page web application designed to read sales data from a `data.csv` file, calculate the total sum of the 'sales' column, and display it prominently on the webpage.

## Features

*   **CSV Data Processing**: Fetches `data.csv` from the project root and parses its content.
*   **Sales Aggregation**: Automatically identifies the 'sales' column and sums its numerical values.
*   **Dynamic Display**: Shows the calculated total sales in a dedicated element on the page.
*   **Responsive Design**: Utilizes Tailwind CSS for a fully responsive and modern user interface.
*   **User Feedback**: Provides simple success or error notifications for data loading.

## Project Structure

The project consists of a single HTML file and a CSV data file:

*   `index.html`: The main web application file, containing all HTML, CSS (Tailwind CSS via CDN), and JavaScript logic.
*   `data.csv`: The comma-separated values file containing the sales data to be processed.

## Getting Started

To run this application, you only need a web browser. Follow these steps:

1.  **Clone or Download**: Obtain the project files (at least `index.html` and `data.csv`).
2.  **Place `data.csv`**: Ensure the `data.csv` file is located in the same directory as `index.html`.
3.  **Open `index.html`**: Simply open the `index.html` file in your preferred web browser.

The application will automatically fetch `data.csv`, calculate the total sales, and display the result.

### `data.csv` Format

The `data.csv` file is expected to have a header row, and at least one column named `sales` (case-insensitive). For example:

```csv
product,sales,region
Laptop,1200.50,North
Keyboard,75.00,South
Mouse,25.99,East
Monitor,300.75,West
```

The application will parse the `sales` column and sum its values.

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **Tailwind CSS**: For all styling and responsive design.
*   **JavaScript (ES6+)**: For fetching, parsing, and processing the CSV data.
*   **Bootstrap 5 (CDN)**: Included as per request, though primary styling is handled by Tailwind CSS.

## Contribution

Feel free to fork this project or suggest improvements. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
