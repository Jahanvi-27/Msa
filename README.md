
@LoginConfig(authMethod = "MP-JWT")
Keep the existing @JsonbTransient annotations to avoid circular JSON output.

F. StudentService.java - SEARCH BY DATE
Location:
MSAApp / com.mycompany.msaapp.service / StudentService.java
Code:
@Path("/students")
@Produces(MediaType.APPLICATION_JSON)
public class StudentService {

    @PersistenceContext(unitName = "JPU")
    private EntityManager em;

    @GET
    @Path("/by-date")
    public List<Students> getStudentsByDate(
            @QueryParam("startDate") String startDate,
            @QueryParam("endDate") String endDate) throws Exception {

        SimpleDateFormat sf = new SimpleDateFormat("yyyy-MM-dd");
        Date start = sf.parse(startDate);
        Date end = sf.parse(endDate);

        return em.createQuery(
            "SELECT s FROM Students s WHERE " +
            "s.courseStartingDate >= :start AND " +
            "s.courseEndingDate <= :end", Students.class)
            .setParameter("start", start)
            .setParameter("end", end)
            .getResultList();
    }
}

G. CourseService.java - SEARCH BY COURSE AND DIVISION

Create a Java class named CourseService in:
MSAApp / com.mycompany.msaapp.service

Code:

package com.mycompany.msaapp.service;

import Entity.Students;
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import java.util.List;

@Path("/courses")
@Produces(MediaType.APPLICATION_JSON)
public class CourseService {

    @PersistenceContext(unitName = "JPU")
    private EntityManager em;

    @GET
    @Path("/search")
    public List<Students> searchStudents(
            @QueryParam("name") String name,
            @QueryParam("division") String division) {

        return em.createQuery(
            "SELECT s FROM Students s WHERE " +
            "s.course = :name AND s.division = :division",
            Students.class)
            .setParameter("name", name)
            .setParameter("division", division)
            .getResultList();
    }
}


3. Run:

A. Client configuration

Location:
MSAClient/src/main/resources/META-INF/microprofile-config.properties

Code:

myclient/mp-rest/url=http://localhost:53383/MSAApp/rest

B. StudentClient.java

Create or update:
MSAClient / com.mycompany.msaclient.service / StudentClient.java

Code:

package com.mycompany.msaclient.service;

import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.annotation.ClientHeaderParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/students")
@RegisterRestClient(configKey = "myclient")
@ClientHeaderParam(name = "Authorization",
    value = "Bearer PASTE_CURRENT_TOKEN_HERE")
public interface StudentClient {

    @GET
    @Path("/by-date")
    @Produces(MediaType.APPLICATION_JSON)
    String getStudents(
        @QueryParam("startDate") String startDate,
        @QueryParam("endDate") String endDate);
}


C. StudentServlet.java - SHOW DATE SEARCH IN A TABLE

Create or update:
MSAClient / com.mycompany.msaclient.service / StudentServlet.java

Code:

package com.mycompany.msaclient.service;

import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import jakarta.json.*;
import java.io.*;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@WebServlet("/StudentServlet")
public class StudentServlet extends HttpServlet {

    @Inject
    @RestClient
    StudentClient client;

    protected void doGet(HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        String start = request.getParameter("startDate");
        String end = request.getParameter("endDate");

        out.println("<h2>Student Search By Date</h2>");
        out.println("<form method='get'>");
        out.println("Start Date: <input type='date' name='startDate' required><br><br>");
        out.println("End Date: <input type='date' name='endDate' required><br><br>");
        out.println("<input type='submit' value='Search'>");
        out.println("</form>");

        if (start != null && end != null) {

            String result = client.getStudents(start, end);
            JsonArray students = Json.createReader(
                new StringReader(result)).readArray();

            out.println("<table border='1' cellpadding='8'>");
            out.println("<tr><th>SPID</th><th>Name</th><th>Division</th><th>Course</th></tr>");

            for (JsonValue value : students) {
                JsonObject s = value.asJsonObject();

                out.println("<tr>");
                out.println("<td>" + s.getInt("spid") + "</td>");
                out.println("<td>" + s.getString("name") + "</td>");
                out.println("<td>" + s.getString("division") + "</td>");
                out.println("<td>" + s.getString("course") + "</td>");
                out.println("</tr>");
            }

            out.println("</table>");
        }
    }
}

D. CourseClient.java

Create a Java interface named CourseClient in:
MSAClient / com.mycompany.msaclient.service

Code:

package com.mycompany.msaclient.service;

import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.annotation.ClientHeaderParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/courses")
@RegisterRestClient(configKey = "myclient")
@ClientHeaderParam(name = "Authorization",
    value = "Bearer PASTE_CURRENT_TOKEN_HERE")
public interface CourseClient {

    @GET
    @Path("/search")
    @Produces(MediaType.APPLICATION_JSON)
    String search(
        @QueryParam("name") String name,
        @QueryParam("division") String division);
}

Use the same current JWT token format as StudentClient.

E. CourseServlet.java

Create a Servlet named CourseServlet.
URL pattern: /CourseServlet

Code:

package com.mycompany.msaclient.service;

import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import jakarta.json.*;
import java.io.*;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@WebServlet("/CourseServlet")
public class CourseServlet extends HttpServlet {

    @Inject
    @RestClient
    CourseClient client;

    protected void doGet(HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        String name = request.getParameter("name");
        String division = request.getParameter("division");

        out.println("<h2>Search By Course and Division</h2>");
        out.println("<form method='get'>");
        out.println("Course Name: <input type='text' name='name' required><br><br>");
        out.println("Division: <input type='text' name='division' required><br><br>");
        out.println("<input type='submit' value='Search'>");
        out.println("</form>");

        if (name != null && division != null) {

            String result = client.search(name, division);
            JsonArray students = Json.createReader(
                new StringReader(result)).readArray();

            out.println("<table border='1' cellpadding='8'>");
            out.println("<tr><th>SPID</th><th>Name</th><th>Division</th><th>Course</th></tr>");

            for (JsonValue value : students) {
                JsonObject s = value.asJsonObject();

                out.println("<tr>");
                out.println("<td>" + s.getInt("spid") + "</td>");
                out.println("<td>" + s.getString("name") + "</td>");
                out.println("<td>" + s.getString("division") + "</td>");
                out.println("<td>" + s.getString("course") + "</td>");
                out.println("</tr>");
            }

            out.println("</table>");
        }
    }
}

package com.mycompany.msaapp;

import jakarta.ws.rs.ApplicationPath;
import jakarta.ws.rs.core.Application;
import org.eclipse.microprofile.auth.LoginConfig;

@ApplicationPath("/rest")
@LoginConfig(authMethod = "MP-JWT")
public class ApplicationConfig extends Application {
}

package com.mycompany.msaapp.service;

import Entity.Students;
import jakarta.annotation.security.RolesAllowed;
import jakarta.json.JsonObject;
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import jakarta.transaction.Transactional;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.List;

@Path("/students")
@Produces(MediaType.APPLICATION_JSON)
public class StudentService {

    @PersistenceContext(unitName = "JPU")
    private EntityManager em;

    // SEARCH STUDENTS BY DATE
    @GET
    @Path("/by-date")
    @RolesAllowed({"user", "admin"})
    public List<Students> getStudentsByDate(
            @QueryParam("startDate") String startDate,
            @QueryParam("endDate") String endDate) throws Exception {

        SimpleDateFormat sf =
                new SimpleDateFormat("yyyy-MM-dd");

        Date start = sf.parse(startDate);
        Date end = sf.parse(endDate);

        return em.createQuery(
                "SELECT s FROM Students s "
                + "WHERE s.courseStartingDate >= :start "
                + "AND s.courseEndingDate <= :end",
                Students.class)
                .setParameter("start", start)
                .setParameter("end", end)
                .getResultList();
    }

    // INSERT STUDENT
    @POST
    @Path("/insert")
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.TEXT_PLAIN)
    @RolesAllowed({"admin"})
    @Transactional
    public String insertStudent(JsonObject json) throws Exception {

        Students s = new Students();

        s.setSpid(json.getInt("spid"));
        s.setName(json.getString("name"));
        s.setDivision(json.getString("division"));
        s.setCourse(json.getString("course"));

        SimpleDateFormat sf =
                new SimpleDateFormat("yyyy-MM-dd");

        s.setCourseStartingDate(
                sf.parse(json.getString("courseStartingDate")));

        s.setCourseEndingDate(
                sf.parse(json.getString("courseEndingDate")));

        em.persist(s);

        return "Student inserted successfully!";
    }
}

myclient/mp-rest/url=http://localhost:53383/MSAApp/rest

package com.mycompany.msaclient.service;

import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.annotation.ClientHeaderParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/students")
@RegisterRestClient(configKey = "myclient")
@ClientHeaderParam(
    name = "Authorization",
    value = "Bearer PASTE_CURRENT_TOKEN_HERE"
)
public interface StudentClient {

    // SEARCH BY DATE
    @GET
    @Path("/by-date")
    @Produces(MediaType.APPLICATION_JSON)
    String getStudents(
            @QueryParam("startDate") String startDate,
            @QueryParam("endDate") String endDate);

    // INSERT STUDENT
    @POST
    @Path("/insert")
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.TEXT_PLAIN)
    String insertStudent(String student);
}
package com.mycompany.msaclient.service;

import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import java.io.*;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@WebServlet("/StudentInsertServlet")
public class StudentInsertServlet extends HttpServlet {

    @Inject
    @RestClient
    StudentClient client;

    @Override
    protected void doGet(HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        PrintWriter out = response.getWriter();

        out.println("<html><body>");
        out.println("<h2>Insert Student</h2>");

        out.println("<form method='post' action='StudentInsertServlet'>");

        out.println("SPID: <input type='number' name='spid' required><br><br>");
        out.println("Name: <input type='text' name='name' required><br><br>");
        out.println("Division: <input type='text' name='division' required><br><br>");
        out.println("Course: <input type='text' name='course' required><br><br>");

        out.println("Starting Date: <input type='date' name='startDate' required><br><br>");
        out.println("Ending Date: <input type='date' name='endDate' required><br><br>");

        out.println("<input type='submit' value='Insert Student'>");

        out.println("</form>");
        out.println("</body></html>");
    }

    @Override
    protected void doPost(HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        PrintWriter out = response.getWriter();

        try {
            int spid = Integer.parseInt(
                    request.getParameter("spid"));

            String name = request.getParameter("name");
            String division = request.getParameter("division");
            String course = request.getParameter("course");

            String startDate = request.getParameter("startDate");
            String endDate = request.getParameter("endDate");

            String json = "{"
                    + "\"spid\":" + spid + ","
                    + "\"name\":\"" + escapeJson(name) + "\","
                    + "\"division\":\"" + escapeJson(division) + "\","
                    + "\"course\":\"" + escapeJson(course) + "\","
                    + "\"courseStartingDate\":\"" + startDate + "\","
                    + "\"courseEndingDate\":\"" + endDate + "\""
                    + "}";

            String result = client.insertStudent(json);

            out.println("<h2>" + result + "</h2>");

        } catch (Exception e) {
            out.println("<h2>Student insertion failed!</h2>");
            out.println("<p>" + e.getMessage() + "</p>");
        }

        out.println("<br><a href='StudentInsertServlet'>Insert Another Student</a>");
    }

    private String escapeJson(String value) {
        return value.replace("\\", "\\\\")
                .replace("\"", "\\\"")
                .replace("\n", "\\n")
                .replace("\r", "\\r");
    }
}
package com.mycompany.msaclient.service;

import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import java.io.*;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@WebServlet("/StudentSearchServlet")
public class StudentSearchServlet extends HttpServlet {

    @Inject
    @RestClient
    StudentClient client;

    @Override
    protected void doGet(HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        PrintWriter out = response.getWriter();

        out.println("<html><body>");
        out.println("<h2>Search Students By Date</h2>");

        out.println("<form method='post'>");

        out.println("Start Date: <input type='date' name='startDate' required><br><br>");
        out.println("End Date: <input type='date' name='endDate' required><br><br>");

        out.println("<input type='submit' value='Search'>");

        out.println("</form>");
        out.println("</body></html>");
    }

    @Override
    protected void doPost(HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        PrintWriter out = response.getWriter();

        try {
            String startDate = request.getParameter("startDate");
            String endDate = request.getParameter("endDate");

            String result = client.getStudents(startDate, endDate);

            out.println("<h2>Student Search Result</h2>");
            out.println("<pre>" + result + "</pre>");

        } catch (Exception e) {
            out.println("<h2>Search failed!</h2>");
            out.println("<p>" + e.getMessage() + "</p>");
        }
    }
}
