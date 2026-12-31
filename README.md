# eogm-scanner

Camera check-in page for the Singapore Hainan Hwee Kuan 2026 EOGM (19 Dec 2026).

Counter staff open the page on a phone or tablet, enter the staff PIN, and scan the barcode on the back of a member's NRIC. The page keeps only the last 4 characters, looks the member up in the EOGM check-in system (Google Apps Script), and checks them in after staff confirm the name.

- No member data is stored in this repository or on the phone.
- The full NRIC number never leaves the phone; only the last 4 characters are sent.
- All data stays in the private Google Sheet behind the Apps Script web app, which requires the staff PIN.

`zxing.min.js` is [@zxing/library](https://github.com/zxing-js/library) 0.21.3 (Apache-2.0), used when the browser has no built-in barcode reader (for example iPhone Safari).

## events/

Check-in page for committee members and volunteers at Singapore Hainan Hwee Kuan (HHK) and Kheng Chiu Tin Hou Kong (THK) events. It uses its own Google Sheet and program, separate from the EOGM. No names or PINs are stored in this repository.
