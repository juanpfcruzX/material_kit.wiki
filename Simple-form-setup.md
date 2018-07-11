How to set up radio buttons with simple_form and material kit:

in config/initializers/simple_form_bootstrap.rb


`  config.wrappers :custom_boolean, tag: 'fieldset', class: 'form-group', error_class: 'form-group-invalid', valid_class: 'form-group-valid' do |b|`
    `b.use :html5`
    `b.optional :readonly`
    `b.wrapper :form_check_wrapper, tag: 'div', class: 'custom-control custom-checkbox' do |bb|`
      `bb.use :input, class: 'custom-control-input', error_class: 'is-invalid', valid_class: 'is-valid'`
      `bb.use :label, class: 'custom-control-label'`
      `bb.use :full_error, wrap_with: { tag: 'div', class: 'invalid-feedback' }`
      `bb.use :hint, wrap_with: { tag: 'small', class: 'form-text text-muted' }`
    `end`
  `end`



Restart the server

Then, in views:

`= f.input :some_input, wrapper: :inline_checkbox`