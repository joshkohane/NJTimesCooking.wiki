`{`
    `entities: {`
        `users: {`
            `1: {`
                `id: 1,`
                `username: 'jersey_mike',`
                `email: 'fromjerz@gmail.com',`
                `sessionToken: 'asdfjk1308uaer',`
                `imageUrl: 'thisisaurl.com'`
            `},`
            `2: {`
                `id: 2,`
                `username: 'jimmy_john',`
                `email: 'lovesandwiches@gmail.com',`
                `sessionToken: 'asdlkj2089u3t',`
                `imageUrl: 'thisisaurl.com'`
            `}`
        `},`
        `recipes: {`
            `1: {`
                `id: 1,`
                `title: 'Bagels',`
                `yield: '8 to 10',`
                `time: '3 hours',`
                `description: 'The most amazing bagel you ever will have',`
                `author_id: 1`
            `},`
            `2: {`
                `id: 2,`
                `title: 'Lasagna',`
                `yield: '12 servings',`
                `time: '7 hours',`
                `description: 'Cheesy and delicious',`
                `author_id: 2`
            `}`
        `},`
        `ingredients: {`
            `1: {`
                `id: 1,`
                `recipe_id: 1,`
                `amount: '300',`
                `item: 'grams Whole wheat flour',`
            `},`
            `2: {`
                `id: 2,`
                `recipe_id: 2,`
                `amount: '2',`
                `item: 'cups Mozzerella Cheese',`
            `}`
        `},`
        `directions: {`
            `1: {`
                `id: 1,`
                `recipe_id: 1,`
                `step_number: 1,`
                `direction: 'Knead the dough in a standing mixture until smooth'`
            `},`
            `2: {`
                `id: 2,`
                `recipe_id: 2,`
                `step_number: 2,`
                `direction: 'Simmer the tomato sauce for 30-35 minutes'`
            `}`
        `},`
        `saves: {`
            `1: {`
                `id: 1,`
                `recipe_id: 1,`
                `user_id: 1`
            `},`
            `2: {`
                `id: 2,`
                `recipe_id: 1,`
                `user_id: 2`
            `}`
        `},`
        `comments: {`
            `1: {`
                `id: 1,`
                `comment: 'These are not the best bagels I ever had.',`
                `user_id: 1,`
                `recipe_id: 1`
            `},`
            `2: {`
                `id: 2,`
                `comment: 'This lasagna is perfect!! I switched cheese for tofu and it needed much more salt but otherwise perfect!!!',`
                `user_id: 2,`
                `recipe_id: 2`
            `}`
        `},`
        `tags: {`
            `1: {`
                `id: 1,`
                `tag: 'Breakfast',`
                `recipe_id: 1`
            `},`
            `2: {`
                `id: 2,`
                `tag: 'Dinner',`
                `recipe_id: 2`
            `}`
        `}`
    `},`
    `ui: {`
        `modal: true/false`
    `},`
    `errors: {`
        `userErrors: [],`
        `sessionErrors: [],`
        `recipeErrors: []`
    `},`
    `session: { currentUser: 1 }`
`}`