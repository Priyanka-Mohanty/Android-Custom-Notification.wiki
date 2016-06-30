## Introduction

Here, i am describes about :

# 1. How to send Notification from your application.
# 2. How to Customize the Notification.
# 3. How to add Action Button in Notification.
# 4. How to implemented Explict Intent in Notification.
# 5. How to implemented Implicit Intent in Notification.

       `// Set Notification Title
        String strTitle = "You Got New Notification.";
        // Set Notification Text
        String strText = "Hi,How are You?";

        //This is the proper solution for Open Some Activity  after clicking the action in notification

        // Open InfoActivity Class on "Info" Button Click
        Intent intentInfo = new Intent(this, InfoActivity.class);
        // Send data to InfoActivity Class
        intentInfo.putExtra("title", strTitle);
        intentInfo.putExtra("text", strText);
        // Open InfoActivity.java Activity
        PendingIntent pIntentInfo = PendingIntent.getActivity(this, 0, intentInfo, PendingIntent.FLAG_UPDATE_CURRENT);

        //This is the proper solution for dismiss the dialog

        //Create an Intent for the BroadcastReceiver
        Intent intentDismiss = new Intent(context, HandleBroadcastReceiver.class);
        //Create the PendingIntent
        PendingIntent pIntentDismiss = PendingIntent.getBroadcast(context, 0, intentDismiss, 0);

        //Create Notification using NotificationCompat.Builder
        NotificationCompat.Builder builder = new NotificationCompat.Builder(this)
                // Set Icon
                .setSmallIcon(R.drawable.ic_launcher)

                // Set Title
                .setContentTitle(strTitle)
                // Set Text
                .setContentText(strText)
                // Add an Action Button below Notification
                .addAction(android.R.drawable.ic_menu_close_clear_cancel, "Dismiss", pIntentDismiss)
                .addAction(android.R.drawable.ic_menu_info_details, "Info", pIntentInfo)
                // Set PendingIntent into Notification
                .setContentIntent(pIntentDismiss)
                // showing action button on notification
                .setPriority(Notification.PRIORITY_MAX)
                .setWhen(0)
                .setColor(0x0079c0)
                /* Increase notification number every time a new notification arrives */
                .setNumber(++numMessages)

                // Dismiss Notification
                .setAutoCancel(true);

        // Create Notification Manager
        NotificationManager notificationmanager = (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);
        // Build Notification with Notification Manager
        notificationmanager.notify(0, builder.build());`




## Output

![First Screen](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-114831.png)

![Second Screen ](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-114936.png)

![Third Screen](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-114849.png)![Fourth Screen](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-114908.png)

![Fifth Screen](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-114944.png)![Sixth Screen](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-115003.png)

![Seven Screen](https://github.com/Priyanka-Mohanty/Android-Custom-Notification/blob/master/Images/Screenshot_20160630-115008.png)




