# Innovate2.0 Backend

This repository contains the backend for the Innovate2.0 project, designed to support hackathon idea management, orchestration, and business logic.

## Project Structure

- `main.py`: Entry point for the backend application.
- `requirements.txt`: Python dependencies.
- `agents/`: Contains agent modules for various roles (architect, business, risk, scrum, strategist).
- `api/`: API routes and initialization.
- `core/`: Core logic including configuration, database, schemas, and validators.
- `orchestration/`: Pipeline and state management for orchestration.
- `services/`: Business services such as export and RAG (Retrieval-Augmented Generation).

## Setup

1. Clone the repository:
   ```sh
   git clone <repo-url>
   ```
2. Navigate to the project directory:
   ```sh
   cd innovate2.0-backend
   ```
3. Create a virtual environment and activate it:
   ```sh
   python -m venv .env
   .env\Scripts\activate
   ```
4. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```

## Running the Application

Run the backend server:
```sh
python main.py
```

## Contributing

1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Submit a pull request.

## License

This project is licensed under the MIT License.
