# oddball-code-challenge-repo-1758293234733-sampson-full-stack-developer

# Coding Challenge

## Problem Description
Hi Bryce! This coding challenge is designed for the Full Stack Developer position at Wilcore and is set at a junior level. You will work on building a simple form service that adheres to the requirements of modern web applications. The goal is to create a functional front-end React component and a back-end API in Ruby on Rails that can handle form submissions.

## Requirements
- Develop a React component that allows users to input their name and email address.
- Create a Ruby on Rails API that receives the form submission and stores it in a simple in-memory structure.
- Ensure that the React component validates the email format before submission.
- The application should be able to handle form submissions and return a success message.

## Technical Specifications  
- The React component should be created using functional components and hooks.
- The Ruby on Rails API should be able to handle POST requests at the `/api/submit` endpoint.
- Use JavaScript ES6+ syntax for the React component.
- The Rails application should have a single model for storing submissions.
- Ensure proper error handling for both the front-end and back-end.

## Starter Files

### File 1: `app/controllers/submissions_controller.rb`
```ruby
class SubmissionsController < ApplicationController
  def create
    submission = Submission.new(submission_params)
    if submission.save
      render json: { message: 'Submission successful!' }, status: :created
    else
      render json: { error: 'Submission failed!' }, status: :unprocessable_entity
    end
  end

  private

  def submission_params
    params.require(:submission).permit(:name, :email)
  end
end
```

### File 2: `app/models/submission.rb`  
```ruby
class Submission < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true, format: { with: /\A[^@\s]+@[^@\s]+\z/, message: "must be a valid email format" }
end
```

### File 3: `src/components/Form.js` 
```javascript
import React, { useState } from 'react';

const Form = () => {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    if(!email.includes('@')) {
      setMessage('Invalid email format');
      return;
    }
    
    const response = await fetch('/api/submit', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ name, email }),
    });

    if (response.ok) {
      setMessage('Submission successful!');
    } else {
      setMessage('Submission failed!');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input 
        type="text" 
        value={name} 
        onChange={(e) => setName(e.target.value)} 
        placeholder="Name" 
      />
      <input 
        type="email" 
        value={email} 
        onChange={(e) => setEmail(e.target.value)} 
        placeholder="Email" 
      />
      <button type="submit">Submit</button>
      <p>{message}</p>
    </form>
  );
};

export default Form;
```

## Sample Data (if applicable)
No sample data is necessary for this challenge, as the form will accept user input.

## Evaluation Criteria
- Correctness: The application must function as intended without errors.
- Code Quality: Code should be clean, readable, and follow best practices.
- Validation: Ensure that email validation works correctly and provides appropriate feedback.
- Error Handling: Proper error handling on both the front-end and back-end.

## Submission Instructions
Please submit your completed files in a zip format. Ensure that your submission includes the following files: `app/controllers/submissions_controller.rb`, `app/models/submission.rb`, and `src/components/Form.js`.