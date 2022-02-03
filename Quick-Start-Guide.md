# Installation

## Git clone

The fastest way to start using this module is to clone it from git into AOSService\PackagesLocalDirectory

On cloud hosted environments AOSService is usually on disk k: so open command line and run commands:

    k:
    cd k:\AOSService\PackagesLocalDirectory
    git clone https://github.com/shadowchamber/WHSRFAux.git

On self hosted VHD environments AOSService is usually on disk c: so open command line and run commands:

    c:
    cd c:\AOSService\PackagesLocalDirectory
    git clone https://github.com/shadowchamber/WHSRFAux.git

Then open visual studio and build module WHSRFAux

## Deployable package

Alternatively you can install latest deployable package from [releases](https://github.com/shadowchamber/WHSRFAux/releases)

# New menu item functionality creation

## Menu item

As usual we create new menu item from web interface, nothing special is required.

## Create required classes

### Based on WhsWorkExecuteDisplayAux

We should inherit new class from WhsWorkExecuteDisplayAux and set attribute to use service method "process" (name it as you like) in service class "WHSRFDataServiceAux" (name it as you like).


    [WHSWorkExecuteMode(WHSWorkExecuteMode::NewMenuItem)]
    [WHSRFDataServiceAux(classStr(NewMenuItemService), methodStr(NewMenuItemService, process))]
    public class WHSWorkExecuteDisplayNewMenuItem extends WhsWorkExecuteDisplayAux
    {

    }

Additionally we can add info method to show additional step information:

	public void infoWHSLicensePlateId(NewFeatureModel _model)
	{
		info(_model.parmWHSLicensePlateId());
	}
	
and we can add 'visible' method to specify condition when this field should be shown to user.
	
	public boolean visibleWHSLicensePlateId(NewFeatureModel _model)
    {
        WHSRFMenuItemTable menuItem;

        select firstonly NewFeatureMenuItemOption from menuItem
            where menuItem.MenuItemName == pass.lookupStr(#MenuItem);

        return menuItem.NewFeatureMenuItemOption;
    }

### Data Contract

	[DataContract, WHSRFModelAux("@NewModel:NewFeatureTitle")]
	public class NewFeatureModel
	{
		private WHSLicensePlateId whsLicensePlate;

		[DataMember, WHSRFModelFieldAux(1)]
		public WHSLicensePlateId parmWHSLicensePlateId(WHSLicensePlateId _whsLicensePlate = whsLicensePlate)
		{
			whsLicensePlate = _whsLicensePlate;
		
			return whsLicensePlate;
		}
	}

Additionally we can add validation method:

	public boolean validateWHSLicensePlateId()
	{
		boolean res = true;
		
		return res;
	}
	
if it fails the process stops on current step.



### Service Class

	public class NewMenuItemService
	{
		public void process(NewFeatureModel _model, WHSRFDataServiceProcessArgsAux _args)
		{
			if (_model.parmWHSLicensePlateId() == '')
			{
				// if license plate is empty then reset the whole process.
				_args.parmReset(true);

				return;
			}
			
			// show info on success page
			info(_model.parmWHSLicensePlateId());

			// TODO: do required work
		}
	}
