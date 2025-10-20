# Compréhension
## Expliquez les lignes suivantes et leur intérêt

```
type User = {
    name: string,
    role: string,
    email: string,
}
```

## Expliquez le rôle des mots clés Omit et Pick dans la définition d'un type

## Commentez l'implémentation du composant suivant :

```
import { useState, useEffect } from "react";

export default function PostsList({ posts }: any) {

    const [posts, setPosts] = useState<string[]>([]);

    useEffect(() => {
        fetch("https://api.example.com/posts")
            .then(response => response.json())
            .then(data => setPosts(data))
            .catch(error => setError(error));
    }, []);

    return (
        <div>
            <ul>
                {posts.map((post) => (
                    <li key={post.id}>{post.title}</li>
                ))}
            </ul>
        </div>
    )
}
```

## Commentez l'implémentation de la fonction suivante :

```
import prisma from "@/lib/prisma";

async function archiveUser(user: any) {

    await prisma.user.update({
        where: { id: user.id },
        data: { isArchived: true }
    });
    await prisma.post.updateMany({
        where: { userId: user.id },
        data: { isArchived: true }
    });

    return { success: true };
}
```

# Exercices
## Leetcode easy 136

```
Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.

You must implement a solution with a linear runtime complexity and use only constant extra space.

 

Example 1:

Input: nums = [2,2,1]

Output: 1

Example 2:

Input: nums = [4,1,2,1,2]

Output: 4

Example 3:

Input: nums = [1]

Output: 1

 

Constraints:

1 <= nums.length <= 3 * 104
-3 * 104 <= nums[i] <= 3 * 104
Each element in the array appears twice except for one element which appears only once.
````

## GroupBy
```
Implémentez la fonction groupBy qui prend en paramètre un tableau d'objets et un critère de groupement et retourne un objet avec les critères de groupement comme clés et les tableaux d'objets correspondants comme valeurs.

Exemple :

const users = [
{ id: 1, name: 'Alice', role: 'admin', department: 'IT' },
{ id: 2, name: 'Bob', role: 'user', department: 'IT' },
{ id: 3, name: 'Charlie', role: 'admin', department: 'Sales' },
{ id: 4, name: 'Diana', role: 'user', department: 'Sales' }
];

const byRole = groupBy(users, 'role');
console.log(byRole);

Output:
{
    admin: [
        { id: 1, name: 'Alice', role: 'admin', department: 'IT' },
        { id: 3, name: 'Charlie', role: 'admin', department: 'Sales' }
    ],
    user: [ 
        { id: 2, name: 'Bob', role: 'user', department: 'IT' },
        { id: 4, name: 'Diana', role: 'user', department: 'Sales' }
    ]
}
```

## Anagrammes

```
Implémentez la fonction groupByAnagrams qui prend en paramètre un tableau de chaînes de caractères et retourne un tableau de tableaux d'anagrammes.

Exemple :
const array: string[] = ["eat", "ate", "tea", "tan", "bat", "nat"]
console.log(groupByAnagrams(array));

Output:
[
    ["eat", "ate", "tea"],
    ["tan", "nat"],
    ["bat"]
]
```
