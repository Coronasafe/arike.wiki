1. Use _form partial for creating forms.
2. For edit and new use the above partial. (Example: you can checkout patients_controller.rb and views/patients)
3. Run rails `db:seed` for creating sample data in database.
4. Runnning rake `db:setup` will automatically create dummy data.
5. Only `Full Name` field is required. We do not require First Name field.
6. Where-ever addressing of user is required, `Full name` will be used