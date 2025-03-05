# Welcome to the ActiveForm Builder Wiki!

## ActiveForm Gem Structure and Components

The ActiveForm gem provides a dynamic form builder for Rails applications with Active Admin integration. The gem allows you to create custom forms with various field types and attach them to any model using polymorphic associations.

### Core Components

#### Form Model:
- Stores form definitions in JSONB format
- Supports various field types (text, number, email, select, checkboxes, radio)
- Manages field properties like required, min/max length, placeholder, etc.

#### FormSubmission Model:
- Stores form responses in JSONB format
- Links to models using polymorphic associations
- Provides methods for accessing question/answer pairs

#### HasActiveForm Concern:
- Easy integration with any model via `include ActiveForm::HasActiveForm`
- Automatically registers models with the form system
- Provides helper methods for accessing forms and submissions

#### Form Builder UI:
- JavaScript-based UI for building forms in Active Admin
- Drag-and-drop fields with configuration options
- Preview capability

#### Form Rendering Helpers:
- Helper methods to render forms in views
- Helper methods to display form responses
- Customizable rendering options

### Rails Integration

#### Engine:
- Mounts as a Rails engine at `/active_form`
- Provides routes for form display and submission
- Compatible with Rails 6.1+ through 8.0

#### Active Admin Integration:
- Custom form fields for Active Admin
- Admin interfaces for form building
- Admin interfaces for viewing submissions

#### Migrations:
- Creates necessary database tables
- Uses JSONB for efficient storage (PostgreSQL)

### Features

#### Dynamic Form Building:
- Multiple field types
- Field validation options
- Custom field properties

#### Model Association:
- Forms can be associated with multiple model types
- Models can use multiple forms
- Auto-registration of models

#### Form Submission:
- Form data stored as JSON
- Linked to model records via polymorphic association
- Easy access to question/answer pairs

#### Customization:
- Custom field types can be added
- Custom validators can be registered
- View rendering can be customized

### Rails 7 and 8 Compatibility

We've ensured the gem is compatible with Rails 7 and 8 by:
- Updating the asset pipeline integration
- Supporting both Sprockets and Propshaft
- Adding importmap-rails support
- Using appropriate autoloading patterns
- Setting version constraints in the gemspec

This gem structure provides a solid foundation for building dynamic forms in Rails applications with Active Admin, with a clean API and extensive customization options.
