# Ajout d'une nouvelle page

Ce document explique comment ajouter une nouvelle page à l’application **Find My Teammates** en utilisant **React Navigation** et des paramètres typés.

---

## Étapes à suivre

### 1. Créer le composant de la nouvelle page

Créer un fichier dans le dossier `src/pages` pour y définir le nouveau composant d’écran.

```tsx
// Exemple : src/pages/MyNewScreen.tsx
import { View, Text } from "react-native";
import { BaseParamsList } from "@navigation/RouteParams";
import { NativeStackScreenProps } from "@react-navigation/native-stack";

export const MyNewScreen = ({ route, navigation }: NativeStackScreenProps<BaseParamsList, "MyNewScreen">) => {
    const { params } = route

    return (
        <View>
            <Text>Bienvenue sur la nouvelle page !</Text>
            {params?.message && <Text>{params.message}</Text>}
        </View>
    );
};
```

### 2. Définir les paramètres dans `BaseParamsList`

Dans le fichier des types de navigation (`src/RouteParams.ts`), ajouter l’entrée correspondante à la nouvelle page :

```tsx
export type BaseParamsList = {
    // ... autres routes
    MyNewScreen: { message?: string }; // ou `undefined` si aucun paramètre
};
```

### 3. Enregistrer la page dans le MainNavigator

Dans le fichier MainNavigator.tsx, ajouter une nouvelle entrée dans le Navigator.

```tsx
import { MyNewScreen } from "@pages/MyNewScreen";

// ...

<Screen name="MyNewScreen" component={MyNewScreen} />
```

### 4. Naviguer vers la nouvelle page

Depuis un autre écran, utiliser useNavigation() pour naviguer vers la nouvelle page.

```tsx
import { useNavigation } from "@react-navigation/native";
import type { NativeStackNavigationProp } from "@react-navigation/native-stack";
import type { BaseParamsList } from "@navigation/RouteParams";

const { navigate } = useNavigation<NativeStackNavigationProp<BaseParamsList>>()

// Navigation avec paramètres
navigate("MyNewScreen", { message: "L'application Find My Teammates est la meilleur application pour créer son équipe à l'université" });

// Navigation sans paramètres
navigate("MyNewScreen");
```

## Fichiers principaux

Les fichiers de navigation se trouvent dans le répertoire `src/navigation`
- `AppNavigator.tsx`
- `MainNavigator.tsx`
- `AuhtenticationNavigator.tsx`
- `BottomTabNavigator.tsx`
- `RouteParams.ts`
