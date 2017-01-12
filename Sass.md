## Sass Installation

Sass was installed using this command under Ubuntu 16.04

`sudo su -c "gem install sass"`

It makes Css variables possible and being able to name them as how their property are used within the project.
Our folders are structured this way in the project (web/dev/)

`SASS  |`
      `|`
      `Modules |`
              `|`
              `_all.sass`
              `_colors.sass`
              `_typography.sass`
              `etc ..`
      `Views   |`
              `|`
              `_base.sass`
              `_imports.sass`
              `baptism.sass`
              `footer.sass`
              `header.sass`
              `etc ..`
      `main.sass`

## Imports

It is possible to import variables from a folder to another and then using the main file that will be used with `@import "*file_name*"`