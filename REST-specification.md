REST specification
Terms:
An email is compared to cattle and the analogy is used throughout. Sometimes, stretched to the point of it being nauseating! Blame Omkar Ekbote for it.

1. POST on fodder: 
  Input: Data stream of donor details. (Ideally an excel sheet)
  Output: 200/err_string

2. GET on fodder/ingredients: Get headers from excel
  Input: None
  Output: List of headers

3. POST on attachment: Set attachment template and directory
  Input: {attachment_template: string, dir_path: string}
  Output: 200/err_string

4. POST on email: Set template for to, cc, sub, body
  Input: {to: to_template,for: ...}
  Output: 200/err_string

    4.1 POST on email\test 
    Input: data_stream, to_email
    Output: 200/err_string

    4.2 POST on email\send
    Input: data_stream
    Output: 200/err_string

5. GET on vomit: Will include excel contents + pdf name + email + sent_mail + send_mail
  Input: None
  Output: data_stream

6. POST on email_server: server_details 
  input: {smtp_server: name, smtp_port: port...}
  Output: 200/err_string

Mapping of user action to REST calls:
* Selects excel to fetch email info:                       1
* Maps columns in excel to donor name, child...:           2,3
* Selects pdf dir for attachment and specify the template: 3
* Set email template: i.e. to, cc, sub, body etc.:         4
* Get report:                                              5
* Sets server details:                                     6
* Send test mail:                                          4.1
* Send actual mail:                                        4.2
* View list of remaining emails:                           5