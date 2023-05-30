# Rules
* Antiquarians always have an Unknown Work and may have other known works
* Works belong to a single Antiquarian
* Works are ordered with respect to Antiquarians and this order is changeable
* Works will always have an Unknown Book and may have other known books
* Books are ordered with respect to Works and their order is changeable
* FragmentLink objects create a link between Fragments and Antiquarians
* FragmentLink objects must specify a Work (can be Unknown Work)
* FragmentLink objects must specify a Book belonging to that Work (can be Unknown Book)
* FragmentLink objects can describe whether the connection to the antiquarian, work and/or book is definite or not
* Multiple links can exist for each fragment, even to different Books within the same Work
* Fragment links have an order with respect to their Antiquarian
* Fragment links have an order with respect to Works (where applicable)
* Fragment links have an order with respect to Books (where applicable)
* Order with respect to Work is dependent upon the order of the Book the Fragment is linked to. Unknown Books have order N+1 where N is the number of Books.
* Order with respect to Antiquarian is dependent upon the order of the Work the Fragment is linked to. Unknown Works have order N+1 where N is the number of Works.

# Naming Fragments
General formula:
`A: W MI [=A MJ]`
Where:
* A = Antiquarian name
* W = Work name
* M = Material type: F = Fragment / T = Testimonium / A = Anonymous Fragment
* I = Order with respect to the Work
* J = Order with respect to the Antiquarian

## Also
Where a fragment has multiple links, alternative names derived from these links may appear in brackets after the principle name.