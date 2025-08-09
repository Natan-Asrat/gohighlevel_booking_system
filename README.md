# GoHighLevel Booking System
- The user completes a calendar form to schedule an appointment. Staff members are assigned via round robin to handle the appointment, and the assigned staff member's calendar is updated accordingly. A confirmation email is sent to the new lead, along with a notification email to the assigned staff member.

- No-shows and cancellations are managed smoothly and professionally.

## Input
- New lead books an appointment.

![new lead booking](./screenshots/test_form.png)

## Output
- Calendar is updated.

![populate](./screenshots/updated.png)

- Invitation sent to new lead.

![invite](./screenshots/invitation.png)

- New opportunity added to the pipeline.

![new opp](./screenshots/new_opp.png)

- Confirmation email sent to the new lead.

![confirm](./screenshots/customer.png)

- Email notification sent to the assigned user.

![notis](./screenshots/agent.png)

- Workflow execution:

![workflow exec](./screenshots/execution_log.png)


## Steps

- Setup people to receive bookings for calendar.

    ![my staff](./screenshots/my_staff.png)

- Choose calendar type

    - Choose `Round Robin`

    ![choose](./screenshots/choose_calendar.png)

- Create calendar

    ![create](./screenshots/create_calendar.png)
    
    - Configure the meeting by clicking on `Edit` icon

        ![configure](./screenshots/configure.png)


- Check the page

    ![page](./screenshots/booking_page.png)

- For multiple staff users in a round robin, you can alternate which staff gets the appointment by setting different availability times for each staff such that on some hours or days one of the staff members will receive the calls and others get it on different times.

- To receive information from user use a form 

    ![form](./screenshots/form.png)

- Test the booking and check it was saved.

    ![saved](./screenshots/saved.png)

- You can use the calendar in other websites using the `embed` code or you can use it in your funnels.

- To connect `Google Calendar` and sync it with the GHL calendar, go to the settings -> Calendar -> Connections and add Google Calendar.

    ![conn](./screenshots/connections.png)

    - Add Google

    ![add](./screenshots/addgoogle.png)

    - Add Linked Calendar in the Configuration below:

    ![link](./screenshots/link.png)

    - Make sure both Linked Calendar and Conflict Calendar point to your calendar

    ![config](./screenshots/config.png)

    - Set location to google meet in meeting details.

    ![location](./screenshots/assign_location.png)

    - Fill the form again and test that it's adding the appointment to Google Calendar.

    ![test](./screenshots/test2.png)

- To send email confirmation and reminders, go to Automation and create a folder.

    ![create folder](./screenshots/create_folder.png)

    - Create workflow with `Appointment Confirmation + Reminder` template.

    ![create workflow](./screenshots/choose_appointment_template.png)

    - Select the trigger and add filter saying `in calendar` and choose your calendar.

    ![filter](./screenshots/add_filter.png)

    - Select the confirmation node and configure the message. You can add values by clicking on the tag icon.

    ![tag](./screenshots/add_tags.png)

    - Delete unwanted actions used in the template.

    ![delete](./screenshots/delete_unused.png)

    - Add an `internal notification` node to send you an email about the new appointment.

    ![internal](./screenshots/internal.png)

    - To put the user in a pipeline, create a pipeline in Opportunities. Add the `Create Opportunity` node.
    
    ![pipe](./screenshots/create_pipeline.png)

    ![no opps](./screenshots/no_opps.png)

    ![node](./screenshots/opp_node.png)

    
    - Add an `Assign to User` node at the top.

    ![assign](./screenshots/assign_user.png)

    - Publish and Save

    ![workflow](./screenshots/workflow.png)

- If the lead doesn't show up to the appointment, go to Calendar -> Appointment list view and change the status to `no show`.

    ![no show](./screenshots/appointment_no_show.png)

    - Create another workflow from scratch with trigger being `Appointment status`.

    ![trigger](./screenshots/no_show_workflow_trigger.png)

    - Remove the user from the other workflow so no reminder is sent.

    ![remove](./screenshots/remove_from_workflow.png)

    - Add other actions like sending an email as necessary.

- Do the same for cancellation by creating another workflow where the filter for `Appointment status` is `cancelled`.

## Contact
 - LinkedIn: [Natan Asrat](https://linkedin.com/in/natan-asrat)
 - Gmail: nathanyilmaasrat@gmail.com
 - Telegram: [Natan Asrat](https://t.me/fail_your_way_to_success)
 - Youtube: [Natville](https://www.youtube.com/@natvilletutor)
 - Website: [Portfolio](https://natanasrat.com)