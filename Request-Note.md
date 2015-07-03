Feature Request: A function to enumerate fasls.

=====

Hi.

I am using slime on Allegro CL.

I have recently tried to make a standalone binary includes swank-server fasls.

Because Allegro's EXCL:GENERATE-APPLICATION requires paths of fasls
arranged by their dependencies,
I needed to enumarate them using internal symbols of slime-loader.

So, I want a good way to enumerate fasls of swank.


This pull-request addes a function to do so, named list-swank-fasls.

Using this function, I succesfully created a swank-server binary.


```
(in-package :cl-user)

(excl:generate-application
"test-swank-server"
"./acl-swank-server/"
(swank-loader::list-swank-fasls)
:include-compiler nil
:restart-init-function 'swank:create-server
;; :read-init-files nil
;; :print-startup-message nil
;; :ignore-command-line-arguments t
;; :suppress-allegro-cl-banner t
;; :include-locales nil
:allow-existing-directory t)
```