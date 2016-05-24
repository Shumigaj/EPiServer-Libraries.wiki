1. Overview

* Main view



* Delete operation



* Pagination



2. Internal DDS object (AllowEditingFromDdsEditor attribute)

* DynamicDataStoreObject available

	[AllowEditingFromDdsEditor]
	[EPiServerDataStore(AutomaticallyCreateStore = true, AutomaticallyRemapStore = true)]
	public class AppStores : IDynamicDataStoreObject
	{
		public Identity Id { get; set; }
		public int Name { get; set; }
	}


* Without IDynamicDataStoreObject

	[AllowEditingFromDdsEditor]
	[EPiServerDataStore(AutomaticallyCreateStore = true, AutomaticallyRemapStore = true)]
	public class AppStores
	{
		public Identity Id { get; set; }
		public int Name { get; set; }
	}

3. External DDS objects (IExternalDynamicObjects interface)

* Implementation

	public class ExternalDynamicObjects : IExternalDynamicObjects
	{
		public List<Type> GetItems()
		{
			return new EditableList<Type>
			{
				typeof(AppStores)
			};
		}
	}

* Initialization

	container.For<IExternalDynamicObjects>().Use<ExternalDynamicObjects>();

4. Localization file example for CMS resources

	<?xml version="1.0" encoding="utf-8"?>
	<languages>
	  <language name="English" id="en">
		<DDS>
		  <AppStores>
			<Name>Stores</Name>
			<Description></Description>
			<RemovalWindow>
			  <Message>This action can damage the application. Do you really want delete this item?</Message>
			</RemovalWindow>
			<Properties>
			  <Id>
				<caption>Id</caption>
				<help></help>
			  </Id>
			  <Name>
				<caption>Name</caption>
				<help></help>
			  </Name>
			</Properties>
		  </AppStores>
		</DDS>
	  </language>
	</languages>