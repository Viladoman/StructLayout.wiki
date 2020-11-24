#Unreal Engine 4 Configuration

In this page we will show how to use [Struct Layout](https://github.com/Viladoman/StructLayout) with Unreal Engine 4 projects.

TODO ~ WIP - Add Extra steps done for unreal projects
TODO ~ WIP - PCH explanation

## Issue with PrimaryAssetId operator == and != 

There is a compilation error that occurs at the PrimaryAssetId.h with the operator == and !=. There is already a [pull request](https://github.com/EpicGames/UnrealEngine/pull/7547) to fix it on the Unreal Engine repository.

The error looks like this:
```
D:\Code\Unreal\Engine\Source\Runtime\CoreUObject\Public/UObject/PrimaryAssetId.h:34:15: error: use of overloaded operator '==' is ambiguous (with operand types 'const FName' and 'const FPrimaryAssetType')
                return Name == Other;
                       ~~~~ ^  ~~~~~
```

Meanwhile, the fix is to replace in *Engine\Source\Runtime\CoreUObject\Public\UObject\PrimaryAssetId.h*: 

```
bool operator==(const FPrimaryAssetType& Other) const
{
	return Name == Other;
}

bool operator!=(const FPrimaryAssetType& Other) const
{
	return Name != Other;
}
```

for 

```
bool operator==(const FPrimaryAssetType& Other) const
{
	return Name == Other.Name;
}

bool operator!=(const FPrimaryAssetType& Other) const
{
	return Name != Other.Name;
}
```