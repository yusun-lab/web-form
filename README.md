# Vue Web Form

A responsive and interactive web form built with Vue 3, demonstrating form handling, validation, and dynamic input fields.

## Features

- User registration form with email and password
- Role selection dropdown
- Dynamic skills input with keyboard shortcuts
- Form validation
- Responsive design
- Real-time error feedback
- Modern UI with clean styling

## Project Setup

```bash
# Install dependencies
npm install

# Compile and hot-reload for development
npm run serve

# Compile and minify for production
npm run build

# Lint and fix files
npm run lint
```

## Usage

1. Fill in the email and password (password must be at least 6 characters)
2. Select a role from the dropdown
3. Add skills by typing and pressing `Alt + ,`
4. Accept the terms and conditions
5. Submit the form

## Form Validation

- Email must be a valid email format
- Password must be at least 6 characters long
- Role selection is required
- Terms and conditions must be accepted

## Technologies Used

- Vue 3 (Composition API with `<script setup>`)
- Vue CLI
- CSS3 for styling
- HTML5 form elements

## Project Structure

```
src/
├── components/
│   └── SignupForm.vue  # Main form component
├── App.vue             # Root component
└── main.js             # Application entry point
```

## Customization

You can customize the form by modifying the following:

- Add more form fields in `SignupForm.vue`
- Update validation rules in the `handleSubmit` method
- Modify the styling in the `<style>` section
- Add more roles or skills as needed
