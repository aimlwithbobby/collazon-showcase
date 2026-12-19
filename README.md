# Collazon

**A student marketplace for CT Group, Shahpur Campus**

[Visit Collazon](https://collazon.tech/) · [Creator on GitHub](https://github.com/aimlwithbobby)

Students can find a second-hand textbook, borrow engineering equipment for a semester, or give away hostel essentials. Collazon connects students so they can agree on a handover directly.

> **Private source code**  
> This repository is a public showcase. The original application code, database scripts and deployment configuration are kept out of this repository. It contains no runnable copy of Collazon.

![Collazon homepage with campus categories and search](screenshots/home.png)

## Finding an item

Students can search by keyword and narrow results by category, condition, price or campus. The marketplace separates items for sale, rentals, swaps and free giveaways.

![Marketplace filters and listings including an engineering drafter and free earphones](screenshots/marketplace.png)

## From browsing to a handover

1. **Browse** the listings as a guest.
2. **Sign in** to save an item or contact its owner.
3. **Discuss** the condition, price and pickup details in a private conversation.
4. **Meet on campus** to inspect the item and complete the exchange. Collazon does not process payments.

<details>
<summary>View the sign-in screen</summary>

![Sign-in dialog with Google and email options](screenshots/login.png)

</details>

## Publishing a listing

A student adds photos, a description, the condition and the terms of the exchange. An administrator reviews the submission before it appears in the marketplace. Students can report a listing for further review.

```mermaid
flowchart LR
    A[Student submits item] --> B[Admin review]
    B -->|Approved| C[Public listing]
    B -->|Rejected| D[Stays unpublished]
    C --> E[Student contacts owner]
    E --> F[Campus handover]
```

## Engineering

Built with Next.js, React, TypeScript, Tailwind CSS, Supabase and PostgreSQL. [Explore the architecture](ARCHITECTURE.md) to see how the app separates public listings from private conversations.

---

Created by [Bobby](https://github.com/aimlwithbobby) · [Usage and permissions](NOTICE.md)
