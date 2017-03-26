1.	Create “Win32 Console Application” (nameWinDbg) with visual studio.
2.	Select Application type as “DLL”.
3.	Add a “Module-Definition File (.def)” called “wdbrowser” to the project. (It can be named anything). One way to export your extension function is by specifying the function names in the EXPORTS section of the .def file. You may you use other ways of exporting functions, such as __dllexport.
 
4.	Configure the project “Additional include Directories” to point to header files that comes with Windbg. Default folder for x86 is “C:\Program Files\Debugging Tools for Windows (x86)\sdk\inc”.
5.	Configure the project “Additional Library Directories” to point to library files that comes with Windbg. Default folder  for x86 libraries  is  “”C:\Program Files\Debugging Tools for Windows (x86)\sdk\lib\i386″”.
6.	The library, “dbgeng.lib ” & “dbgeng.dll” has the implementation of the Debug engine exported functions. So, add “dbgeng.lib” in “Additional Dependencies”.
7.	Add name of the module definition file created above.




8.	Now Include the following required headers files in “stdafx.h”
#include <windows.h>

#include <imagehlp.h>

#include <wdbgexts.h>

#include <dbgeng.h>

#include <extsfns.h>
9.	Declare following two global variables in your extension project main implementation file WinDbg.cpp
#include "stdafx.h"


#pragma comment(lib, "dbgeng.lib" )

EXT_API_VERSION g_ExtApiVersion = { 1, 1, EXT_API_VERSION_NUMBER, 0 };

WINDBG_EXTENSION_APIS ExtensionApis = { 0 };

IDebugAdvanced2*	gAdvancedDebug2 = NULL;

IDebugControl4*		gDebugControl4 = NULL;

IDebugControl*		gExecuteCmd = NULL;

IDebugClient*		gDebugClient = NULL;

VOID WDBGAPI WinDbgExtensionDllInit(PWINDBG_EXTENSION_APIS lpExtensionApis, USHORT usMajorVersion, USHORT usMinorVersion)

{

	ExtensionApis = *lpExtensionApis;

	HRESULT hResult = S_FALSE;

	if (hResult = DebugCreate(__uuidof(IDebugClient), (void**)&gDebugClient) != S_OK)

	{

		dprintf("Acuqiring IDebugClient* Failled\n\n");

		return;

	}

	if (hResult = gDebugClient->QueryInterface(__uuidof(IDebugControl), (void**)&gExecuteCmd) != S_OK)

	{

		dprintf("Acuqiring IDebugControl* Failled\n\n");

		return;

	}

	if (hResult = gDebugClient->QueryInterface(__uuidof(IDebugAdvanced2), (void**)&gAdvancedDebug2) != S_OK)

	{

		dprintf("Acuqiring IDebugAdvanced2* Failled\n\n");

		return;

	}

	if (hResult = gDebugClient->QueryInterface(__uuidof(IDebugControl4), (void**)&gDebugControl4) != S_OK)

	{

		dprintf("Acuqiring IDebugControl4* Failled\n\n");

		return;

	}

}

LPEXT_API_VERSION WDBGAPI ExtensionApiVersion(void)

{

	return &g_ExtApiVersion;

}

10.	Next step is to – implement debug engine’s callback interface IDebugOutputCallbacks . Debug engine callbacks your implementation of IDebugOutCallbacks::Output() with output as a result of the commands that are executed by your extension function.
 http://msdn.microsoft.com/en-us/library/cc265716.aspx   for detailed information about IDebugOutputCallbacks::Output()

Add the following new class in a header file that inherits the IDebugOutputCallbacks interface .

Out.hpp
#pragma once
#include <string>

#include <sstream>

class StdioOutputCallbacks : public IDebugOutputCallbacks

{

private:

	std::string m_OutputBuffer;

	//

	//This buffer holds the output from the command execution.

	//

	CHAR m_OutPutBuffer[4096];

public:

	void InitOutPutBuffer();

	std::string GetOutputBuffer()
	{

		return m_OutputBuffer;

	};

	void ClearOutPutBuffer()
	{

		m_OutputBuffer = "";

	};

	STDMETHOD(QueryInterface)( THIS_ IN REFIID InterfaceId, OUT PVOID* Interface );

	STDMETHOD_(ULONG, AddRef)( THIS );

	STDMETHOD_(ULONG, Release)( THIS);

	// IDebugOutputCallbacks.

	STDMETHOD(Output)( THIS_ IN ULONG Mask, IN PCSTR Text );

};

extern StdioOutputCallbacks g_OutputCb;



Out.cpp
#include <windows.h>

#include <dbgeng.h>


StdioOutputCallbacks g_OutputCb;

extern IDebugControl*    gExecuteCmd;
extern IDebugClient*     gDebugClient;


STDMETHODIMP

StdioOutputCallbacks::QueryInterface( THIS_ IN REFIID InterfaceId, OUT PVOID* Interface)
{

	*Interface = NULL;

	if (IsEqualIID(InterfaceId, __uuidof(IUnknown)) ||

		IsEqualIID(InterfaceId, __uuidof(IDebugOutputCallbacks)))

	{

		*Interface = (IDebugOutputCallbacks *)this;

		AddRef();

		return S_OK;

	}

	else

	{

		return E_NOINTERFACE;

	}

}

STDMETHODIMP_(ULONG) StdioOutputCallbacks::AddRef( THIS)
{

	// This class is designed to be static so

	// there’s no true refcount.

	return 1;

}

STDMETHODIMP_(ULONG) StdioOutputCallbacks::Release(THIS)
{

	// This class is designed to be static so

	// there’s no true refcount.

	return 0;

}

STDMETHODIMP

StdioOutputCallbacks::Output(THIS_ IN ULONG Mask, IN PCSTR Text)
{

	UNREFERENCED_PARAMETER(Mask);

	m_OutputBuffer += Text;

	return S_OK;

}

void StdioOutputCallbacks::InitOutPutBuffer()
{

	m_OutputBuffer.erase();

}

//Add implementation of your extension function.In this example, we choose to implement an extension that displays the variable names, types in the frame 2 of the current thread.The implementation is :

DECLARE_API(dvf3)
{

	//

	// Install output callbacks.

	//

	if ((gDebugClient->SetOutputCallbacks((PDEBUG_OUTPUT_CALLBACKS)&g_OutputCb)) != S_OK)

	{

		dprintf("*****Error while installing Outputcallback.*****\n\n");

		return;

	}

	//

	// Since frame count starts from 0 index, we have to pass 2 as parameter for .frame command for the frame# 2

	//

	//Execute command to extrac 2nd frame.

	if (gExecuteCmd->Execute(DEBUG_OUTCTL_THIS_CLIENT | //Send output to only outputcallbacks

		DEBUG_OUTCTL_OVERRIDE_MASK |

		DEBUG_OUTCTL_NOT_LOGGED,

		".frame 2",

		DEBUG_EXECUTE_DEFAULT) != S_OK)

	{

		dprintf("Executing.frame 2 failled\n");

		return;

	}

	//Execute command to extrac 2nd frame.

	if (gExecuteCmd->Execute(DEBUG_OUTCTL_THIS_CLIENT | //Send output to only outputcallbacks

		DEBUG_OUTCTL_OVERRIDE_MASK |

		DEBUG_OUTCTL_NOT_LOGGED,

		"dv / i / t / v",

		DEBUG_EXECUTE_DEFAULT) != S_OK)

	{

		dprintf("Executing dv / i / t / v failled\n");

		return;

	}

	dprintf("***** Extracting locals & formal params from frame 2 * ****");

	dprintf("\n%s\n", g_OutputCb.GetOutputBuffer().c_str());

}

DECLARE_API(help)
{
	dprintf("Any Debug Extensions\n\n");
	dprintf("!command <ADDRESS register> - Dumps 20 strings in"\
		"ANSI/UNICODE using this address as a pointer to strings (useful for" \
		"dumping strings on the stack) \n");
}

11.	In the wdbrowser.def file export the function.
LIBRARY "windbg.dll"

EXPORTS
   	WinDbgExtensionDllInit
ExtensionApiVersion
	dvf3
help

12.	 Re-build the project. Copy the .DLL from release folder to a folder where Windbg looks for extension DLLs. (On x86 machine default location is  “<Drive letter>\Program Files\Debugging Tools for Windows (x86)\winext”)
13.	Start windbg and open a full user mode dump. Type .load windbg and hit enter to load the extension DLL into Windbg process space.
14.	!dvf3 or !windbg.dvf3


