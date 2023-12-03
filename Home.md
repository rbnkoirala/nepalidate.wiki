Welcome to the nepalidate wiki!
## Installation

To install the Nepali Date application, follow these steps:

1. Navigate to the `frappe-bench` directory:

    ```shell
    cd frappe-bench
    ```
2. Clone the repository to your local machine:

    ```shell
    git get-app https://github.com/frappe/nepalidate.git
    ```
    
3. Install the application dependencies:

    ```shell
    bench install-app nepalidate
    ```

4. Run the Frappe development server:

    ```shell
    bench start
    ```

5. Open your web browser and visit `http://localhost:8000`.

6. Log in to the Frappe application using your credentials.

7. Go to the "Desk" and click on the "Setup" module.

8. In the "Installed Applications" section, click on "Nepali Date".

9. Enable the "Nepali Date" application.

10. You can now use the Nepali Date features in your Frappe application.

## How to Usage?

Check on Client Side Script Code
```shell
frappe.ui.form.on("Nepali Date Demo", {
    refresh(frm) {
        add_nepali_date_picker(frm, "nepali_date");   // if you dont want to add nepali date only
        add_nepali_date_picker(frm, "nepali_date_convert", "english_date_convert");   //  if you want to add nepali date and convert to english date      
        add_nepali_date_picker(frm, "nepali_date_time_convert", "english_datetime_convert");  // convert in time field

        add_nepali_date_picker(frm, "nepali_date_convert_one", "english_date_convert_one"); 
       
        
        
    },
    english_date_convert(frm) {
        convert_ADBS(frm, "english_date_convert", "nepali_date_convert");  
    },
    english_datetime_convert(frm) {
        convert_ADBS(frm, "english_datetime_convert", "nepali_date_time_convert");  
    },    
    english_date_convert_one(frm) {
        convert_ADBS(frm, "english_date_convert_one", "nepali_date_convert_one");  
    },
    english_datetime_convert_one(frm) {
        convert_ADBS(frm, "english_datetime_convert_one", "nepali_date_convert_one");  
    }
});
```
