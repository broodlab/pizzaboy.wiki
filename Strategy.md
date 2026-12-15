# Strategy

Pizzaboy is a web application (hereinafter also referred to as _product_) that supports the organization and execution
of a pizza event (hereinafter also referred to as _event_):
Invited guests can order pizzas from the host, who then prepares and serves them.

## The Name

Pizzaboy is the current working title for the project/product.
In case of conflicts with existing company names or domains, or simply because a better name is found in the meantime,
it may be renamed.

## Project Goals

Pizzaboy is a hobby project.
It does not aim for commercial success or a large user base.
Nevertheless, the following primary and secondary goals are defined.
Thereby the following principle applies:
the secondary goals must never jeopardize the primary ones.

### Primary Goals

- Have fun, learn and enjoy the creative freedom.
- Use the product at least once at a private event.

### Secondary Goals

- Meet high standards in the areas of user experience, privacy, security, and software quality.
- Make the product available on the web for a (if needed!) limited number of users in order to
    - generate (high) traffic
    - be exposed to attacks
    - receive user feedback
- Keep the infrastructure costs within reasonable limits. Set quotas wherever possible.

## Product Goals

As described at the beginning of this strategy document, the product helps a host to organize and execute a (primarily
private) pizza event.
At an event like this, invited guests can use their smartphones (or other web-enabled clients or devices) to order
pizzas from the host.

The product offers the user an ordering experience similar to that of a pizza delivery service or restaurant.
The key difference, however, is the lack of a payment feature.
For this reason, the product is less suitable for a commercially oriented event that may require such a feature (unless
it is an all-you-can-eat event where guests pay a fixed amount to the host at the beginning or end).

In order for the host to use the product, they must sign up.
Prior to that (and during subsequent sign-ins), their identity is verified and provided by an identity provider.
During sign-up, the host can stock their inventory with common ingredients, doughs, pizza recipes, and pizza sizes
(hereinafter referred to as _inventory items_).

After the sign-up the host can manage previously imported and new inventory items in the inventory section.

The inventory items form the basis for the creation of an event:
For each event, the host determines which inventory items should be available to guests when they place an order.
Once the event begins, the guest can view the available pizza recipes and then decide which dough, extra toppings, and
size they would like for their pizza.

The host can copy or restart a completed event so that they are not required to create a new one from scratch.

Before the guest can order pizzas, they must check in using the host’s event QR code or link.
A check-in requires only the guest’s name.
Optionally, the host can decide (when configuring the event) whether they want to confirm the guest’s check-in.
This is intended to prevent uninvited guests from attending (especially larger) events.

A participation in an event does not necessarily require the guest to check in:
A guest can also place orders for other guests.

The order list is the main area for the host and guests during an event:
It displays all orders and their current processing status.
The host can confirm or cancel orders.
They can also specify the order in which orders are processed.

The host can delegate the organization and management of an event to an assistant.
The assistant must first sign up in pizzaboy (after being invited by the host).
The assistant then gains full access to the event and order area and can, for example, prioritize orders, maintain the
event inventory, or help prepare the pizzas.

The pizzaboy users can provide feedback on the product at any time.
The host is also asked to share their experience and provide feedback after an event ends.
Feedback helps the developer to improve the product and can also be motivating.

In summary and in addition the product consists of the following main areas / features, grouped by user role:

<ins>Host</ins>

- Sign-Up
- Sign-Off
- Sign-In
- Sign-Out
- Inventory Management
- Assistant Management
- Event Management
- Order Management
- Feedback Provision

<ins>Assistant</ins>

- Sign-Up
- Sign-Off
- Sign-In
- Sign-Out
- Event Management
- Order Management
- Feedback Provision

<ins>Guest</ins>

- Check-In
- Check-Out
- Order Management
- Feedback Provision

## Personas

Per role, the following personas are defined for the product.
From now on, we will use these personas instead of roles in requirements specifications and the like.

### Holly (Host)

<img alt="Holly Brooks" class="persona" src="assets/strategy/persona_holly_brooks.svg" style="background: #eceff1ff; border-radius: 5px; padding: 10px 10px 0; width: 200px;" />

- __Persona Type__: Primary
- __Name__: Holly Brooks
- __Age__: 39
- __Profession__: Software Engineer
- __Hobbies__: Open-Source Contributions, Cooking, Climbing
- __Family Status__: Married to Aston
- __Children__: Leo and Liv
- __Slogan__: _IT makes our life better_.

### Aston (Assistant)

<img alt="Aston Brooks" class="persona" src="assets/strategy/persona_aston_brooks.svg" style="background: #eceff1ff; border-radius: 5px; padding: 10px 10px 0; width: 200px;" />

- __Persona Type__: Secondary
- __Name__: Aston Brooks
- __Age__: 42
- __Profession__: Landscape Architect
- __Hobbies__: Gardening, Cooking, Hiking
- __Family Status__: Married to Holly
- __Children__: Leo and Liv
- __Slogan__: _With analogue tools I’m still more efficient_.

### Gulya (Guest)

<img alt="Gulya Hayes" class="persona" src="assets/strategy/persona_gulya_hayes.svg" style="background: #eceff1ff; border-radius: 5px; padding: 10px 10px 0; width: 200px;" />

- __Persona Type__: Primary
- __Name__: Gulya Hayes
- __Age__: 38
- __Profession__: Bank Clerk
- __Hobbies__: Real Estate, Backpacking, Climbing
- __Family Status__: Single
- __Relation to the Brooks__: Friend of Holly Brooks
- __Slogan__: _A month of travel yields the wisdom of two years_.

### Gus (Guest)

<img alt="Gus Parker" class="persona" src="assets/strategy/persona_gus_parker.svg" style="background: #eceff1ff; border-radius: 5px; padding: 10px 10px 0; width: 200px;" />

- __Persona Type__: Primary
- __Name__: Gus Parker
- __Age__: 15
- __Profession__: Student
- __Hobbies__: Gaming, Music, Football
- __Family Status__: Single
- __Relation to the Brooks__: Friend of Leo Brooks
- __Slogan__: _Food delivery services save you valuable time_.
