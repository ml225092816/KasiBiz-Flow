# KasiBiz Flow

**Smart Business Management. Simple. Offline. Local.**

KasiBiz Flow is an offline-first, mobile-first Android business management application designed for South African informal traders, artisans, small businesses and local service providers.

The project aims to make everyday business administration easier, especially for business owners who work on the move or operate in areas with unreliable internet connectivity.

## Project vision

Many small businesses still create quotations manually, write invoices by hand, and spend time asking customers to send proof of payment. KasiBiz Flow aims to bring these everyday tasks into one simple Android application.

The application is designed around three important daily activities:

1. **Quotations and invoicing** – create and manage quotations and invoices quickly, then share payment requests with customers through WhatsApp.
2. **Payment notification monitoring** – monitor supported payment notifications and help the business owner match an alert to an outstanding invoice.
3. **Offline-first operation** – keep core business tasks available without requiring a continuous internet connection, helping reduce mobile data usage.

> **Important payment note:** A phone notification is an indication that a payment alert was received; it is not conclusive proof that funds have cleared. KasiBiz Flow should clearly distinguish detected notifications from verified payments. Business owners should confirm payments through their bank or payment provider before treating high-value or disputed transactions as settled.

## Main objectives

- Make quotation and invoice creation faster.
- Help business owners keep customer and transaction records organised.
- Reduce unnecessary steps when requesting payment.
- Support business activity when internet access is unavailable.
- Provide a simple interface suitable for everyday mobile use.

## Planned features

- Create, view and manage customer records.
- Generate quotations and invoices.
- Share invoice and payment-request details through WhatsApp.
- Record cash, EFT and other payment methods.
- Monitor user-authorised Android notifications where supported.
- Match payment alerts to outstanding invoices for user review.
- View basic sales and payment summaries.
- Store essential information locally and synchronise only when an internet connection is available, if cloud sync is implemented.

Features are planned and may change as development progresses. A feature should not be considered available until it has been implemented and tested.

## Technology

The initial project direction is a native Android application using:

- **Java** – application development.
- **Android SDK** – native Android components and platform features.
- **Android NotificationListenerService** – for notification monitoring, subject to Android version restrictions and explicit user permission.
- **Local database/storage** – for offline access to business records.
- **WhatsApp sharing** – through Android's supported sharing mechanisms.

The final database, minimum Android version, synchronisation approach and other dependencies will be documented as they are selected.

## Privacy and permissions

- Notification access must be optional, clearly explained and explicitly enabled by the device owner.
- The app should request only the permissions it needs.
- Bank passwords, PINs and card details should never be requested or stored.
- Notification content and business records should be handled carefully and protected on the device.
- Notification monitoring must not be presented as direct access to a bank account or as guaranteed payment verification.

## Getting started

This repository contains the project documentation and source code as development progresses.

To work on the Android application:

1. Install Android Studio.
2. Clone this repository:
   ```bash
   git clone https://github.com/YOUR-GITHUB-USERNAME/kasibiz-flow.git
   ```
3. Open the project in Android Studio.
4. Allow Android Studio to install or synchronise the required Gradle dependencies.
5. Run the application on an Android emulator or a compatible Android device.

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. The project setup instructions will be updated when the initial Android Studio project is committed.

## Development roadmap

- [ ] Complete project requirements and system documentation.
- [ ] Design the application screens and navigation.
- [ ] Set up the Java Android project.
- [ ] Implement customer management.
- [ ] Implement quotation and invoice management.
- [ ] Add WhatsApp sharing.
- [ ] Implement local data storage and offline workflows.
- [ ] Investigate and implement permission-based notification monitoring.
- [ ] Add payment-alert matching and user confirmation.
- [ ] Test on different Android versions and devices.
- [ ] Prepare a release and user guide.

## Contributing

Suggestions, bug reports and contributions are welcome. Please open an issue to discuss a significant change before submitting a pull request.

## Author

**Author:** MLS225092816  
**Email:** [mls225092816@gmail.com](mailto:mls225092816@gmail.com)

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for the full license text.

---

*KasiBiz Flow is a project in development. Its features, architecture and implementation may evolve as the project progresses.*# KasiBiz-Flow