const bookButton = document.querySelector("#book-btn");
const bookingMessage = document.querySelector("#booking-message");

if (bookButton && bookingMessage) {
    bookButton.addEventListener("click", function () {
        bookingMessage.textContent =
            "Visit our Contact page to request a studio session!";
    });
}

const form = document.querySelector("#contact-form");

if (form) {
    const fields = form.querySelectorAll("input, textarea");

    form.addEventListener("submit", function (event) {
        event.preventDefault();

        let valid = true;

        fields.forEach(function (field) {
            const error = document.getElementById(field.id + "-error");
            let message = "";

            if (!field.value.trim()) {
                message = "This field is required.";
            } else if (
                field.type === "email" &&
                !field.validity.valid
            ) {
                message = "Enter a valid email address.";
            }

            error.textContent = message;
            field.setAttribute("aria-invalid", message ? "true" : "false");

            if (message) {
                valid = false;
            }
        });

        document.querySelector("#form-status").textContent =
            valid
            ? "Form validated. This demo does not send messages."
            : "Please correct the errors above.";

        if (!valid) {
            form.querySelector('[aria-invalid="true"]').focus();
        }
    });

    fields.forEach(function (field) {
        field.addEventListener("input", function () {
            document.getElementById(field.id + "-error").textContent = "";
            field.removeAttribute("aria-invalid");
            document.querySelector("#form-status").textContent = "";
        });
    });
}
