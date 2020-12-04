```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: 'Mike',
                lastName: 'Madsen',
                username: 'jersey_mike',
                email: 'fromjerz@gmail.com'
            },
            2: {
                id: 2,
                firstName: 'Jim',
                lastName: 'John',
                username: 'jimmy_john',
                email: 'lovesandwiches@gmail.com'
            }
        },
        recipes: {
            1: {
                id: 1,
                title: 'Bagels',
                yield: '8 to 10',
                time: '3 hours',
                description: 'The most amazing bagel you ever will have',
                authorId: 1
            },
            2: {
                id: 2,
                title: 'Lasagna',
                yield: '12 servings',
                time: '7 hours',
                description: 'Cheesy and delicious',
                authorId: 2
            }
        },
        ingredients: {
            1: {
                id: 1,
                recipeId: 1,
                amount: '300',
                unit: 'grams',
                item: 'Whole wheat flour',
            },
            2: {
                id: 2,
                recipeId: 2,
                amount: '2',
                unit: 'cups',
                item: 'Mozzarella Cheese',
            }
        },
        directions: {
            1: {
                id: 1,
                recipeId: 1,
                stepNumber: 1,
                direction: 'Knead the dough in a standing mixture until smooth'
            },
            2: {
                id: 2,
                recipeId: 2,
                stepNumber: 2,
                direction: 'Simmer the tomato sauce for 30-35 minutes'
            }
        },
        saves: {
            1: {
                id: 1,
                recipeId: 1,
                userId: 1
            },
            2: {
                id: 2,
                recipeId: 1,
                userId: 2
            }
        },
        comments: {
            1: {
                id: 1,
                comment: 'These are not the best bagels I ever had.',
                userId: 1,
                recipeId: 1
            },
            2: {
                id: 2,
                comment: 'This lasagna is perfect!! I switched cheese for tofu and it needed much more salt but otherwise perfect!!!',
                userId: 2,
                recipeId: 2
            }
        },
        tags: {
            1: {
                id: 1,
                tag: 'Breakfast',
                recipeId: 1
            },
            2: {
                id: 2,
                tag: 'Dinner',
                recipeId: 2
            }
        }
    },
    ui: {
        modal: true/false
    },
    errors: {
        sessionErrors: ["Invalid username/password"],
        recipeErrors: ["Recipe does not exist"],
        recipeFormErrors: ["Ingredients cannot be blank"]
    },
    session: { currentUser: 1 }
}
```