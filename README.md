# Registration Form Validation

A simple registration form built with **HTML, CSS, and JavaScript** that provides **real-time form validation** on user input.  
The form validates Name, Email, and Password fields and enables the submit button only when all inputs are valid.

---

## 🚀 Features

### ✔ Real-Time Validation
- **Name** field must not be empty  
- **Email** must follow a valid email pattern  
- **Password** must contain at least **6 characters**

### ✔ Live Error Messages
- Displays clear and user-friendly error messages below each input field.
- Errors update immediately as the user types.

### ✔ Submit Button Control
- Submit button is **disabled** by default.
- Button becomes enabled only when **all fields are valid**.

### ✔ Clean UI
- Styled using CSS for a neat and readable form layout.
- Improves user experience with validation feedback.

---

## 🛠️ Technologies Used

- **HTML** – Form structure  
- **CSS** – Styling for fields, messages, and submit button  
- **JavaScript** – Validation logic and live updates  

---

## 📋 How It Works

1. User types into Name, Email, or Password fields.
2. JavaScript listens to `input` events and validates each field:
   - Name must not be blank  
   - Email must match a regular expression  
   - Password must be at least 6 characters  
3. Errors appear only when the input is invalid.
4. Submit button is enabled only when all three fields pass validation.

---

