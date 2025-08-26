# oddball-code-challenge-repo-1756212596317-bergman-fullstack-engineer

# Coding Challenge

## Problem Description

Hi Josh, we are excited to present you with a coding challenge as part of your interview for the Fullstack Engineer position at Wilcore. In this challenge, you will create a simple web application that allows users to submit forms dynamically. This application will utilize React for the front-end and Ruby on Rails for the back-end.

Your task is to build a form management system where users can create, validate, and submit forms based on a JSON schema. The forms should be built using reusable React components that adhere to the VA Design System. Additionally, you will be required to implement a secure API using Ruby on Rails that supports the submission workflows of these forms.

## Requirements

1. **Frontend (React)**:
   - Create a React application that renders a form based on a provided JSON schema.
   - The form should support multiple field types (text, number, date, etc.) and validation based on the JSON schema.
   - Implement a submit button that sends the form data to the backend API.
   - Ensure that the application is compliant with accessibility standards (WCAG, Section 508).

2. **Backend (Ruby on Rails)**:
   - Set up a Ruby on Rails API that handles form submissions.
   - The API should accept JSON data from the form submission and respond with appropriate success or error messages.
   - Implement validation on the backend to ensure data integrity.

3. **Testing**:
   - Write unit tests for both the front-end React components and the back-end Rails API.

4. **Documentation**:
   - Document your code and provide clear instructions on how to run the application.

## Technical Specifications

- **Frontend**:
  - Use React and any relevant libraries (like react-jsonschema-form).
  - Design for responsiveness and accessibility.

- **Backend**:
  - Use Ruby on Rails to create a REST API.
  - Use SQLite for the database (simple setup).
  - Ensure that you include error handling for validation failures.

## Evaluation Criteria

Your submission will be evaluated based on the following criteria:

- **Functionality**: Does the application work as expected? Are all specified features implemented?
- **Code Quality**: Is the code clean, well-organized, and properly documented?
- **Accessibility**: Does the application comply with accessibility standards?
- **Testing**: Are unit tests present and do they cover the necessary cases?
- **Creativity**: Are there any additional features or design elements that enhance the user experience?

## Submission Instructions

1. Fork the provided GitHub repository (link provided separately).
2. Implement your solution by creating separate directories for the frontend and backend components.
3. Ensure that your code is pushed to your forked repository.
4. Submit a pull request along with a README file that includes:
   - A brief description of your solution.
   - Instructions on how to run both the frontend and backend applications.
   - Any additional notes you think are relevant.

## Starter Code Files

### 1. `form_schema.json`
```json
{
  "title": "User Form",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "title": "Name",
      "minLength": 1
    },
    "age": {
      "type": "number",
      "title": "Age",
      "minimum": 0
    },
    "email": {
      "type": "string",
      "title": "Email",
      "format": "email"
    },
    "submit": {
      "type": "string",
      "title": "Submit"
    }
  },
  "required": ["name", "email"]
}
```

### 2. `FormComponent.js`
```javascript
import React from 'react';
import { Form, Field } from 'react-jsonschema-form';

const FormComponent = () => {
  const schema = require('./form_schema.json'); // Ensure this path is correct
  const onSubmit = ({ formData }) => {
    // Call API to submit form data
    fetch('http://localhost:3000/api/forms', {
      method: 'POST',
      body: JSON.stringify(formData),
      headers: {
        'Content-Type': 'application/json'
      },
    })
    .then(response => {
      if (!response.ok) {
        throw new Error('Network response was not ok');
      }
      return response.json();
    })
    .then(data => {
      console.log('Success:', data);
    })
    .catch((error) => {
      console.error('Error:', error);
    });
  };

  return (
    <Form schema={schema} onSubmit={onSubmit}>
      <div>
        <button type="submit">Submit</button>
      </div>
    </Form>
  );
};

export default FormComponent;
```

### 3. `api_controller.rb`
```ruby
class Api::FormsController < ApplicationController
  skip_before_action :verify_authenticity_token

  def create
    form_data = params.require(:form_data).permit(:name, :age, :email)
    
    # Simulate validation and response
    if form_data[:name].blank? || form_data[:email].blank?
      render json: { error: 'Name and Email are required.' }, status: :unprocessable_entity
    else
      # Handle form submission (e.g., save to database)
      render json: { message: 'Form submitted successfully!' }, status: :created
    end
  end
end
```

### 4. `routes.rb`
```ruby
Rails.application.routes.draw do
  namespace :api do
    resources :forms, only: [:create]
  end
end
```

Feel free to modify the starter files as you see fit, but make sure to address any bugs you encounter as you implement the application. Good luck!