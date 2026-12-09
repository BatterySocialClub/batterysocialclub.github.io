---
title: Contact
permalink: /contact/
---

# Contact & subscribe

<div class="contact-layout">
  <div>
    <p class="lead">Keep in touch with the club.</p>
    <p>Share a resource, suggest a company, collaborate on an idea, or subscribe for occasional community updates.</p>
  </div>

  <form class="contact-form" id="contact-form">
    <label>
      Name
      <input type="text" name="name" autocomplete="name" required>
    </label>
    <label>
      Email
      <input type="email" name="email" autocomplete="email" required>
    </label>
    <label>
      I'm interested in
      <select name="interest">
        <option>Community updates</option>
        <option>Company submissions</option>
        <option>Partnerships</option>
        <option>General questions</option>
      </select>
    </label>
    <label>
      Message
      <textarea name="message" rows="5"></textarea>
    </label>
    <button class="button" type="submit">Send message</button>
    <p class="form-status" id="form-status" role="status"></p>
  </form>
</div>
